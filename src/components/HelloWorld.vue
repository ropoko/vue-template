<script setup lang="ts">
import { ref } from 'vue'

defineProps<{ msg: string }>()

const count = ref(0)
</script>

<template>
	<h1 class="text-5xl leading-tight">{{ msg }}</h1>

	<div class="p-8">
		<button
			type="button"
			@click="count++"
			class="rounded-lg border border-transparent p-3 mb-4 text-base font-medium font-inherit bg-[#1a1a1a] text-white cursor-pointer transition-[border-color] duration-250 hover:border-[#646cff] focus:outline-4 focus:outline-auto focus:outline-[webkit-focus-ring-color] dark:bg-[#f9f9f9] dark:text-black"
		>
			count is {{ count }}
		</button>
		<p>
			Edit
			<code class="font-mono">components/HelloWorld.vue</code> to test HMR
		</p>
	</div>

	<p>
		Check out
		<a
			href="https://vuejs.org/guide/quick-start.html#local"
			target="_blank"
			class="font-medium text-[#646cff] no-underline hover:text-[#535bf2] dark:hover:text-[#747bff]"
			>create-vue</a
		>, the official Vue + Vite starter
	</p>
	<p>
		Learn more about IDE Support for Vue in the
		<a
			href="https://vuejs.org/guide/scaling-up/tooling.html#ide-support"
			target="_blank"
			class="font-medium text-[#646cff] no-underline hover:text-[#535bf2] dark:hover:text-[#747bff]"
			>Vue Docs Scaling up Guide</a
		>.
	</p>
	<p class="text-[#888]">Click on the Vite and Vue logos to learn more</p>
</template>
