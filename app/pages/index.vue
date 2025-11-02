<template>
	<div class="min-h-screen bg-gradient-to-br from-indigo-500 via-purple-500 to-purple-600 p-4 font-sans">
		<header class="flex justify-between items-center mb-4 flex-wrap gap-2">
			<h1 class="text-white text-2xl font-semibold m-0">JavaScript Code Checker</h1>
			<button
				@click="checkCode"
				class="bg-white text-indigo-500 border-none px-6 py-2.5 rounded-lg text-base font-semibold cursor-pointer transition-all duration-200 shadow-md hover:-translate-y-0.5 hover:shadow-lg active:translate-y-0"
			>
				Проверить код
			</button>
		</header>

		<div class="grid grid-cols-1 md:grid-cols-2 gap-4" style="height: calc(100vh - 120px)">
			<div class="flex flex-col">
				<label class="text-white font-medium mb-2 text-sm">Код JavaScript:</label>
				<CodeEditor v-model="code" />
			</div>

			<div class="flex flex-col">
				<label class="text-white font-medium mb-2 text-sm">Результаты проверки:</label>
				<div class="flex-1 p-4 rounded-lg bg-white shadow-lg overflow-y-auto min-h-[200px]">
					<!-- Состояние: проверка не выполнялась -->
					<div v-if="!checked" class="h-full flex items-center justify-center">
						<div class="text-gray-500 italic text-center">
							<div class="text-4xl mb-2">🔍</div>
							<div>Нажмите "Проверить код" для начала проверки</div>
						</div>
					</div>

					<!-- Успешная проверка -->
					<div v-else-if="validationResult.valid" class="h-full flex flex-col items-center justify-center gap-4 p-6">
						<div class="text-6xl font-bold text-green-500 animate-pulse">✓</div>
						<div class="text-2xl font-semibold text-green-600">Код валиден!</div>
						<div class="text-sm text-gray-600 text-center mb-2">Синтаксис JavaScript корректен, ошибок не найдено</div>
						<!-- Показываем результат вычисления, если он есть -->
						<div v-if="validationResult.result !== undefined" class="mt-4 w-full max-w-md">
							<div class="bg-blue-50 border-l-4 border-blue-500 p-4 rounded-lg shadow-sm">
								<div class="font-semibold text-blue-700 mb-2">Результат выполнения:</div>
								<div class="font-mono text-lg bg-white p-3 rounded border border-blue-200 text-gray-800 break-all">
									{{ formatResult(validationResult.result) }}
								</div>
							</div>
						</div>
					</div>

					<!-- Ошибка проверки -->
					<div v-else class="h-full flex flex-col gap-4 w-full p-4">
						<div class="flex items-center gap-3 mb-2">
							<div class="text-4xl font-bold text-red-500">✗</div>
							<div class="font-bold text-xl text-red-600">Обнаружена ошибка</div>
						</div>
						<div class="flex flex-col gap-3">
							<div class="font-semibold text-base text-gray-700">Детали ошибки:</div>
							<div
								class="font-mono text-sm bg-red-50 p-4 rounded-lg border-l-4 border-red-500 break-words text-gray-800 shadow-sm"
							>
								{{ validationResult.error || 'Неизвестная ошибка' }}
							</div>
							<div
								v-if="validationResult.line"
								class="flex items-center gap-2 text-sm bg-yellow-50 p-3 rounded border-l-4 border-yellow-400"
							>
								<span class="font-semibold text-yellow-700">📍 Строка ошибки:</span>
								<span class="font-mono font-bold text-yellow-900">{{ validationResult.line }}</span>
							</div>
							<div v-else class="text-xs text-gray-500 italic">Информация о номере строки недоступна</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<script setup lang="ts">
	import { ref, watch } from 'vue'

	const code = ref('')
	const checked = ref(false)
	const validationResult = ref<{
		valid: boolean
		error?: string
		line?: number
		result?: any
	}>({ valid: false })

	// Сбрасываем результаты проверки при изменении кода
	watch(code, () => {
		if (checked.value) {
			checked.value = false
			validationResult.value = { valid: false }
		}
	})

	function formatResult(result: any): string {
		if (result === null) return 'null'
		if (result === undefined) return 'undefined'
		if (typeof result === 'object') {
			try {
				return JSON.stringify(result, null, 2)
			} catch {
				return String(result)
			}
		}
		if (typeof result === 'function') return '[Function]'
		return String(result)
	}

	function checkCode() {
		// Всегда показываем результаты после проверки
		checked.value = true

		// Проверка на пустой код
		if (!code.value.trim()) {
			validationResult.value = {
				valid: false,
				error: 'Код не может быть пустым. Введите JavaScript код для проверки.'
			}
			return
		}

		try {
			// Создаем функцию-обертку для безопасной проверки синтаксиса
			new Function(code.value)

			// Выполняем код и захватываем результат
			try {
				// Оборачиваем код в функцию, которая возвращает переменную result, если она создана
				const wrappedCode = `
					(function() {
						"use strict";
						${code.value}
						// Если переменная result была создана, возвращаем её
						if (typeof result !== 'undefined') {
							return result;
						}
						return undefined;
					})()
				`

				const executionResult = eval(wrappedCode)

				// Код выполнен успешно
				validationResult.value = {
					valid: true,
					result: executionResult
				}
			} catch (execError: any) {
				// Если это ошибка выполнения (не синтаксическая), всё равно показываем как валидный синтаксис
				// но с информацией об ошибке выполнения
				if (execError instanceof SyntaxError) {
					// Это синтаксическая ошибка
					const errorMessage = execError.message || 'Неизвестная ошибка'
					const lineMatch = errorMessage.match(/(?:\((\d+):\d+\)|line (\d+)|строка (\d+))/i)
					const line = lineMatch ? parseInt(lineMatch[1] || lineMatch[2] || lineMatch[3] || '0') : undefined

					const cleanError = errorMessage
						.replace(/^SyntaxError: /, '')
						.replace(/^Error: /, '')
						.replace(/\s*\(.*?\)/g, '')

					validationResult.value = {
						valid: false,
						error: cleanError || 'Синтаксическая ошибка',
						line
					}
				} else {
					// Ошибка выполнения, но синтаксис правильный
					validationResult.value = {
						valid: false,
						error: execError.message || 'Ошибка выполнения'
					}
				}
			}
		} catch (error: any) {
			// Обработка синтаксических ошибок
			const errorMessage = error.message || 'Неизвестная ошибка'

			// Извлекаем номер строки из сообщения об ошибке
			const lineMatch = errorMessage.match(/(?:\((\d+):\d+\)|line (\d+)|строка (\d+))/i)
			const line = lineMatch ? parseInt(lineMatch[1] || lineMatch[2] || lineMatch[3]) : undefined

			// Очищаем сообщение от префиксов
			const cleanError = errorMessage
				.replace(/^SyntaxError: /, '')
				.replace(/^Error: /, '')
				.replace(/\s*\(.*?\)/g, '')

			validationResult.value = {
				valid: false,
				error: cleanError || 'Синтаксическая ошибка',
				line
			}
		}
	}
</script>
