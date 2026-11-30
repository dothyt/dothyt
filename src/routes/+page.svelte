<script>
	import { Marked } from 'marked';
	import { description, name, social } from '#lib/site.js';
	import source from '../../index.md?raw';

	// Give headings ids (e.g. #publications) so they can be linked to.
	const marked = new Marked({
		renderer: {
			heading({ tokens, depth, text }) {
				const id = text
					.toLowerCase()
					.replace(/[^\w\s-]/g, '')
					.trim()
					.replace(/\s+/g, '-');
				return `<h${depth} id="${id}">${this.parser.parseInline(tokens)}</h${depth}>\n`;
			}
		}
	});

	const content = marked.parse(source);
</script>

<div class="profile">
	<img class="selfie" alt={name} src="assets/img/profile.jpg" />
	<div class="title">{name}</div>
	<div class="description">{description}</div>
</div>

<div class="content">
	{@html content}
</div>

<ul class="social">
	{#each social as { title, href, icon }}
		{@const [width, height, , , path] = icon.icon}
		{@const scale = 256 / height}
		<li>
			<a {href} title="Follow On {title}">
				<!-- A filled circle with the white logo centered on top at half its height. -->
				<svg viewBox="0 0 512 512" aria-hidden="true">
					<circle cx="256" cy="256" r="256" />
					<path d={path} fill="#fff" transform="translate({256 - (width * scale) / 2} 128) scale({scale})" />
				</svg>
			</a>
		</li>
	{/each}
</ul>

<style>
	.profile {
		margin-top: 4rem;
		text-align: center;
	}

	.selfie {
		border-radius: 50%;
		display: block;
		margin: 0 auto 0.75rem;
		width: 120px;
	}

	.title,
	.description {
		font-family: var(--serif);
	}

	.title {
		font-size: 1.5rem;
		font-weight: bold;
	}

	.description {
		color: var(--muted);
	}

	/* index.md content */
	.content :global(h1) {
		font-size: 1.25rem;
		line-height: 1.25;
		margin: 2rem 0 0.5rem;
	}

	.content :global(p) {
		margin: 0.5rem 0;
	}

	.content :global(ul) {
		margin: 0.5rem 0;
		padding-left: 1.4rem;
	}

	.content :global(li) {
		margin-bottom: 1rem;
	}

	.content :global(li > p) {
		margin: 0;
	}

	.social {
		display: flex;
		gap: 1.5rem;
		justify-content: center;
		list-style: none;
		margin: 2rem 0 0;
		padding: 0;
	}

	svg {
		display: block;
		fill: currentColor;
		height: 2.25rem;
		width: 2.25rem;
	}
</style>
