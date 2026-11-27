<template>
  <filter-pill-dropdown
    ref="pill"
    :field-name="fieldName"
    :field-label="fieldLabel"
    :icon="icon"
    :has-filter="hasFilter"
    :apply-disabled="!trimmedGroup || !trimmedName"
    @hide="onDropdownHide"
    @apply="applyFilter"
    @clear="clearFilter"
    @dismiss="$emit('dismiss')"
  >
    <template #value
      >{{ modelValue.group }}/{{ modelValue.name
      }}<template v-if="modelValue.value"
        >={{ modelValue.value }}</template
      ></template
    >

    <b-form-input
      :id="`property-filter-pill-group-${fieldName}`"
      v-model="tmpGroup"
      class="mb-1"
      :placeholder="$t('message.group')"
      :aria-label="$t('message.group')"
      :maxlength="255"
      size="sm"
    ></b-form-input>
    <b-form-input
      :id="`property-filter-pill-name-${fieldName}`"
      v-model="tmpName"
      class="mb-1"
      :placeholder="$t('message.property_name')"
      :aria-label="$t('message.property_name')"
      :maxlength="255"
      size="sm"
    ></b-form-input>
    <b-form-input
      :id="`property-filter-pill-value-${fieldName}`"
      v-model="tmpValue"
      :placeholder="$t('message.property_value')"
      :aria-label="$t('message.property_value')"
      :maxlength="1024"
      size="sm"
    ></b-form-input>
  </filter-pill-dropdown>
</template>

<script>
import FilterPillDropdown from '@/views/components/FilterPillDropdown.vue';

// The API requires group and name together; value is optional.
export default {
  name: 'PropertyFilterPill',
  components: { FilterPillDropdown },
  props: {
    fieldName: {
      type: String,
      required: true,
    },
    fieldLabel: {
      type: String,
      required: true,
    },
    icon: {
      type: String,
      default: null,
    },
    modelValue: {
      type: Object,
      default: () => null,
    },
  },
  emits: ['update:modelValue', 'dismiss'],
  data() {
    return {
      tmpGroup: '',
      tmpName: '',
      tmpValue: '',
    };
  },
  watch: {
    modelValue: {
      immediate: true,
      handler() {
        this.resetForm();
      },
    },
  },
  computed: {
    hasFilter() {
      return !!(this.modelValue?.group && this.modelValue?.name);
    },
    trimmedGroup() {
      return this.tmpGroup.trim();
    },
    trimmedName() {
      return this.tmpName.trim();
    },
  },
  methods: {
    open() {
      this.$refs.pill.open();
    },
    resetForm() {
      const val = this.hasFilter ? this.modelValue : null;
      this.tmpGroup = val?.group ?? '';
      this.tmpName = val?.name ?? '';
      this.tmpValue = val?.value ?? '';
    },
    onDropdownHide() {
      this.resetForm();
    },
    applyFilter() {
      if (!this.trimmedGroup || !this.trimmedName) {
        return;
      }
      this.$emit('update:modelValue', {
        group: this.trimmedGroup,
        name: this.trimmedName,
        value: this.tmpValue.trim() || null,
      });
      this.$refs.pill.hide();
    },
    clearFilter() {
      this.$refs.pill.hide();
      this.$emit('update:modelValue', null);
    },
  },
};
</script>
