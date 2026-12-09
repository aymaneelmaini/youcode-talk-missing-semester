<script setup lang="ts">
import { configs } from '@slidev/client'
const subtitle = configs.title.split(': ').slice(1).join(': ')
</script>

<template>{{ subtitle }}</template>
