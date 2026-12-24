<script lang="ts" setup>
import { useConsoleTagQueryFetch } from "@/composables/use-tag";
import {
  IconArrowDown,
  IconClose,
  VDropdown,
  VEntity,
  VEntityContainer,
  VEntityField,
} from "@halo-dev/components";
import { computed, ref } from "vue";

const props = withDefaults(
  defineProps<{
    modelValue?: string;
    label: string;
  }>(),
  {
    modelValue: undefined,
  }
);

const emit = defineEmits<{
  (event: "update:modelValue", value?: string): void;
}>();

const keyword = ref(undefined);

const { data: tags, refetch } = useConsoleTagQueryFetch({
  keyword,
});

const searchResults = computed(() => tags.value || []);

const dropdown = ref();

const handleSelect = (tag: string) => {
  if (tag === props.modelValue) {
    emit("update:modelValue", undefined);
  } else {
    emit("update:modelValue", tag);
  }

  dropdown.value.hide();
};

const handleCloseTag = (event: Event) => {
  emit("update:modelValue", undefined);
  event.stopPropagation();
};
</script>

<template>
  <VDropdown ref="dropdown" :classes="[':uno: !p-0']" @show="refetch">
    <div
      class=":uno: group flex cursor-pointer select-none items-center border border-[var(--ui-color-border,#e5e7eb)] rounded-lg px-3 text-sm text-[var(--ui-color-foreground-secondary,#4b5563)] leading-9 hover:text-[var(--ui-color-foreground,#111827)]"
      :class="{
        ':uno: font-semibold text-[var(--ui-color-foreground,#111827)]': modelValue !== undefined,
      }"
    >
      <span v-if="!modelValue" class=":uno: mr-0.5">
        {{ label }}
      </span>
      <span v-else class=":uno: mr-0.5"> {{ label }}：{{ modelValue }} </span>
      <span class=":uno: text-base">
        <IconArrowDown :class="{ ':uno: group-hover:hidden': modelValue }" />
        <IconClose
          v-if="modelValue"
          class=":uno: hidden group-hover:block"
          @click="handleCloseTag"
        />
      </span>
    </div>
    <template #popper>
      <div class=":uno: h-96 w-80">
        <div
          class=":uno: border-b border-b-[var(--ui-color-border,#f3f4f6)] bg-[var(--ui-color-surface,#fff)] p-4"
        >
          <FormKit
            id="tagFilterDropdownInput"
            v-model="keyword"
            :placeholder="`输入${label}搜索`"
            type="text"
          ></FormKit>
        </div>
        <div>
          <VEntityContainer>
            <VEntity
              v-for="(tag, index) in searchResults"
              :key="index"
              :is-selected="modelValue === tag"
              @click="handleSelect(tag)"
            >
              <template #start>
                <VEntityField>
                  <template #title>
                    {{ tag }}
                  </template>
                </VEntityField>
              </template>
            </VEntity>
          </VEntityContainer>
        </div>
      </div>
    </template>
  </VDropdown>
</template>
