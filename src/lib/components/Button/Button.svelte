<script>
	// No props yet - we'll add them as we need them
	// Our first prop!
	export let variant = 'primary';
</script>

<button class="btn {variant}">
	<slot />
</button>

<style>
	.btn {
		/* Reset browser defaults */
		border: none;
		padding: 0;

		/* Our custom styling with variables */
		background-color: var(--color-primary);
		padding: var(--spacing-md) var(--spacing-lg);

		/* Make it look and feel like a button */
		color: white;
		border-radius: 4px;
		cursor: pointer;
		font-size: 1rem;

		/* Add smooth transitions */
		transition: background-color 0.2s ease;
	}

	.btn:hover {
		background-color: var(--color-primary-hover);
	}

	.btn:focus {
		outline: 2px solid var(--color-primary);
		outline-offset: 2px;
	}

	.btn:active {
		background-color: var(--color-primary-active);
	}
	/* ADD THESE SECONDARY VARIANT STYLES */
	.btn.secondary {
		background-color: var(--color-secondary);
	}

	.btn.secondary:hover {
		background-color: var(--color-secondary-hover);
	}

	.btn.secondary:active {
		background-color: var(--color-secondary-active);
	}
</style>
