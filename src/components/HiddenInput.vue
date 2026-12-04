<template>
    <div class="input-group mb-3">
        <input
            ref="input"
            v-model="model"
            :type="visibility"
            class="form-control"
            v-bind="$attrs"
            :placeholder="placeholder"
            :maxlength="maxlength"
            :autocomplete="autocomplete"
            :required="required"
            :readonly="readonly"
        />

        <button
            type="button"
            class="btn btn-outline-primary"
            :aria-label="visibility == 'password' ? $t('Show Password') : $t('Hide Password')"
            @click="toggleVisibility()"
        >
            <font-awesome-icon :icon="visibility == 'password' ? 'eye' : 'eye-slash'" aria-hidden="true" />
        </button>
    </div>
</template>

<script>
export default {
    // `id` (and anything else not declared below) must land on the <input>, so a
    // <label for="…"> in the caller resolves to the control instead of this wrapper.
    inheritAttrs: false,
    props: {
        /** The value of the input */
        modelValue: {
            type: String,
            default: "",
        },
        /** A placeholder to use */
        placeholder: {
            type: String,
            default: "",
        },
        /** Maximum length of the input */
        maxlength: {
            type: Number,
            default: 255,
        },
        /** Should the field auto complete */
        autocomplete: {
            type: String,
            default: "new-password",
        },
        /** Is the input required? */
        required: {
            type: Boolean,
        },
        /** Should the input be read only? */
        readonly: {
            type: String,
            default: undefined,
        },
    },
    emits: ["update:modelValue"],
    data() {
        return {
            visibility: "password",
        };
    },
    computed: {
        model: {
            get() {
                return this.modelValue;
            },
            set(value) {
                this.$emit("update:modelValue", value);
            },
        },
    },
    created() {},
    methods: {
        /**
         * Switch between plain text and censored input without replacing the
         * button, so keyboard focus stays on the control after activation.
         * @returns {void}
         */
        toggleVisibility() {
            this.visibility = this.visibility === "password" ? "text" : "password";
        },
    },
};
</script>
