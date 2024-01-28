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

#### `FOOTER COMPONENT`