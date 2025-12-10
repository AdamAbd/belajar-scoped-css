<template>
    <div class="min-h-screen bg-slate-50 selection:bg-indigo-100 selection:text-indigo-800">
        <div class="typo-wrapper">
            <header class="typo-header">
                <h1 class="typo-title">Typography System</h1>
                <p class="typo-subtitle">
                    A showcase of typographic scales and styles using Tailwind CSS <code
                        class="text-sm font-mono bg-slate-200 px-1 py-0.5 rounded text-slate-700">@apply</code>
                    directives for a clean, maintainable architecture.
                </p>
            </header>

            <section class="typo-section">
                <span class="section-label">Headings & Display</span>
                <h1 class="display-text">Display Text</h1>
                <h1 class="h1-sample">Heading Level 1</h1>
                <h2 class="h2-sample">Heading Level 2</h2>
                <h3 class="h3-sample">Heading Level 3</h3>
            </section>

            <section class="typo-section">
                <span class="section-label">Body & Content</span>
                <p class="body-large">
                    This is a large body text. It is often used for lead paragraphs, introductions, or summaries to grab
                    the user's attention immediately.
                </p>
                <p class="body-base">
                    This is the standard base body text. Lorem ipsum dolor sit amet, <a class="link-sample">consectetur
                        adipiscing elit</a>. Mullam feugiat, turpis at vehicula scelerisque, ligula ipsum convallis
                    magna, a sagittis nisi justo in magna.
                </p>
                <p class="body-base">
                    You can highlight parts of the text using a <span class="highlight">highlight class</span> to
                    emphasize key concepts clearly within a sentence.
                </p>

                <blockquote class="blockquote-sample">
                    "Design is not just what it looks like and feels like. Design is how it works."
                </blockquote>

                <div class="mt-8">
                    <button class="btn-primary">Get Started</button>
                </div>
            </section>

            <div class="custom-class">Haloo</div>

            <footer class="text-center text-slate-400 text-sm mt-12 pb-8">
                Built with Vue 3 & Tailwind CSS v4
            </footer>
        </div>
    </div>
</template>

<style scoped>
/* @import "@/assets/home.css"; */
/* @import "@/assets/home-v2.css"; */
@import "@/assets/home-v3.css";

.custom-class {
    @apply text-3xl font-bold text-stone-800 mb-6 leading-snug;
}
</style>