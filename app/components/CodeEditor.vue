<template>
	<textarea
		:value="modelValue"
		@input="handleInput"
		class="flex-1 w-full p-4 border-none rounded-lg font-mono text-sm leading-relaxed resize-none bg-gray-900 text-gray-300 shadow-lg focus:outline-none focus:ring-2 focus:ring-white/30 tab-[2] placeholder:text-gray-600 scrollbar-thin scrollbar-thumb-gray-700 scrollbar-track-gray-900 hover:scrollbar-thumb-gray-600"
		placeholder="Введите или вставьте JavaScript код здесь..."
		spellcheck="false"
	></textarea>
</template>

<script setup lang="ts">
	const props = defineProps<{
		modelValue: string
	}>()

	const emit = defineEmits<{
		'update:modelValue': [value: string]
	}>()

	function handleInput(event: Event) {
		const target = event.target as HTMLTextAreaElement
		emit('update:modelValue', target.value)
	}
</script>

<style scoped>
	/* Кастомный скроллбар для лучшей поддержки */
	textarea::-webkit-scrollbar {
		width: 8px;
		height: 8px;
	}

	textarea::-webkit-scrollbar-track {
		background: #1e1e1e;
	}

	textarea::-webkit-scrollbar-thumb {
		background: #424242;
		border-radius: 4px;
	}

	textarea::-webkit-scrollbar-thumb:hover {
		background: #4e4e4e;
	}
</style>
