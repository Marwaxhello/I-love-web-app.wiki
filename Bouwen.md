#### `SVELTE INSTALLEREN`

**Installeren:**

1. `npm create svelte@latest`

2. `npm install`

3. `npm run dev -- --open`

#### `STRAPI KOPPELEN`

Het koppelen van Strapi ga ik deze sprint niet halen en neem ik dit mee naar de volgende project

***


#### `HEADER COMPONENT`
Search bar

```html	
<section class="search-container">
  <article class="wrapper">
	<form class="searchBar">
			<input
			id="searchQueryInput"
			type="text"
			name="searchQueryInput"
			placeholder="Search anything"
			value=""
			/>
		<button id="searchQuerySubmit" type="submit" name="searchQuerySubmit" aria-label="Search">
			<svg style="width:24px;height:24px" viewBox="0 0 24 24"
				><path
				fill="#fffff"
				d="M9.5,3A6.5,6.5 0 0,1 16,9.5C16,11.11 15.41,12.59 14.44,13.73L14.71,14H15.5L20.5,19L19,20.5L14,15.5V14.71L13.73,14.44C12.59,15.41 11.11,16 9.5,16A6.5,6.5 0 0,1 3,9.5A6.5,6.5 0 0,1 9.5,3M9.5,5C7,5 5,7 5,9.5C5,12 7,14 9.5,14C12,14 14,12 14,9.5C14,7 12,5 9.5,5Z"
				/>
			</svg>
		</button>
	</form>
   </article>
</section>
```
Navigatie

```html
<nav>
    <ul>
       <li><a href="#category1">Coding</a></li>
       <li><a href="#category2">Web lessons</a></li>
       <li><a href="#category3">CSS Challange</a></li>
       <li><a href="#category4">Abroad</a></li>
    </ul>
</nav>
```
#### `WLW LESSEN COMPONENT`
Carousel scroll

```html
	<section class="scroll-container">
		<article class="image-container">
			<img src="hand.jpeg" alt="Accessibility" loading="lazy" />
			<aside class="overlay">
				<p>Accessibility</p>
			</aside>
		</article>
		<article class="image-container">
			<img src="laying.jpeg" alt="Freelance" loading="lazy" />
			<aside class="overlay">
				<p>Freelance</p>
			</aside>
		</article>
		<article class="image-container">
			<img src="creative.jpeg" alt="Nl Design System" loading="lazy" />
			<aside class="overlay">
				<p>Nl Design System</p>
			</aside>
		</article>
		<article class="image-container">
			<img src="zzp.jpeg" alt="Scrum Crash Course" loading="lazy" />
			<aside class="overlay">
				<p>Scrum Crash Course</p>
			</aside>
		</article>
	</section>
```

#### `CSS COMPONENT`
Carousel scroll

```html	<section class="scroll-container">
		<article class="image-container">
			<img src="Team Illustration.jpeg" alt="States of buttons, links etc" loading="lazy" />
			<aside class="overlay">
				<p>States</p>
			</aside>
		</article>
		<article class="image-container">
			<img src="Team Illustration.jpeg" alt="Emoji animation" loading="lazy" />
			<aside class="overlay">
				<p>Emoji Animation</p>
			</aside>
		</article>
	</section>
```

#### `LOVE COMPONENT`

In deze component heb ik leuke Love animaties geimplementeerd!

Dit is geinspireed door Sannes CSS Challanges die ik heb meegenomen en verder  onderzoek heb gedaan naar mijn eigen bronnen en daar mee verder gaan coderen.

```html
<section class="love">
	<div id="cover">
		<div class="re-star">
			<div class="prefix">LOVE</div>
			<div class="suffix">
				<ul>
					<li>WEB</li>
					<li>HTML</li>
					<li>CSS</li>
					<li>JS</li>
					<li>APP</li>
				</ul>
			</div>
		</div>
	</div>
</section>

<section class="heart-center">
	<ul>
		<li class="heart">💜</li>
		<li class="heart">💜</li>
		<li class="heart">💜</li>
		<li class="heart">💜</li>
		<li class="heart">💜</li>
	</ul>
</section>
```

**Text animatie**
Met keyframes werken kan moeilijk zijn maar door het [transform translate](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/translate) te begrijpen help het met het maken van bewegende dingen.

```css

        .love {
		background: var(--wwBlack);
		color: #fbf4f1;
		font-family: var(--wwPrimaryFont);
		margin: 0;
		display: flex;
		flex-direction: column;
		width: 100%;
		height: 50vh;
		font-size: 2.5rem;
	}
	ul {
		list-style: none;
		padding: 0;
		margin: 0;
		transition: all 1s;
		animation: 2s linear 0s infinite roullete;
	}
	#cover {
		margin: auto;
		display: flex;
		flex-direction: column;
	}

	.re-star {
		display: flex;
		flex-direction: row;
	}

	.prefix {
		margin-right: 10px;
	}

	.suffix {
		height: 1em;
		overflow: hidden;
		padding-right: 0.5em;
	}

	@keyframes roullete {
		from {
			transform: translateY(0);
		}
		to {
			transform: translateY(-5.8em);
		}
	}
```

**Hartjes**
Hier heb ik allemaal leuke animation technieken geleerd.

```css
/* Emoji */

	@keyframes heart-animation {
		0%,
		100% {
			transform: translateX(0);
			filter: drop-shadow(0 0 0.5em rgb(145, 25, 147));
		}
		50% {
			transform: translateX(20px);
		}
	}

	.heart {
		display: inline-block;
		margin-right: 25px; /* Adjust the spacing between hearts */
		animation-name: heart-animation;
		animation-duration: 6s;
		animation-iteration-count: infinite;
		animation-direction: normal;
		/* animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1); */
		font-size: 40px;
		padding-top: 4em;
		padding-bottom: 2em;
	}

	.heart-center {
		display: flex;
		justify-content: center;
		align-items: center;
		margin: 0;
		background-color: #ee5e5e;
	}
```

#### **Bronnen**

* https://developer.mozilla.org/en-US/docs/Web/CSS/animation
* https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/translate
* https://codepen.io/shooft/pen/KKJEaLR?editors=0100
* https://css-tricks.com/