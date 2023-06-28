# Week 1
## Introduction
Our team was given the task to create a webapplication for the Buurtcampus Oost that allow users to identify plants based on a picture. PlantSwap is an innovative web application designed to foster social inclusion while promoting the love for plants and gardening. 

This platform brings together individuals from diverse backgrounds, connecting them through their shared interest in plants and creating an inclusive community centered around plants.

### Meetup:bookmark:
Before starting our project we setup a meetup with Mariska Gunsing to get further insight on what we were gonna create for her. Obviously its the ability to identify plants and she also wanted the ability to keep an archive of all the plants that were identified through the webapplication. A nice bonus would also be to find a way how the actual "Swap" mechanic would work.

Mariska mentioned that there was an issue where people just come in and grab a plant without actually swapping a plant.

My team consisted of Me(Russell), Mitchel, Max and Ymaro.



### Tech Stack :globe_with_meridians:
Starting this project me and my team had to choose which programming language we were gonna use and what packages and framework with it. We ended up using NextJS and Sass.

| NextJS |
|:----:|
|![Nextjs](/images/nextjs.webp)|


Next.js is a React framework for server-side rendering (SSR) and static site generation (SSG) that provides an excellent developer experience.

**NextJS provides:**

* Server-side rendering: Next.js allows you to pre-render pages on the server, which improves performance and ensures search engines can crawl and index your content. This makes your website more SEO-friendly and provides a better user experience.

* Static site generation: Next.js supports static site generation, enabling you to generate static HTML files at build time. This approach is ideal for content-focused websites and helps reduce server load.

* Routing and navigation: Next.js has a built-in routing system that simplifies client-side navigation. It automatically generates routes based on your project structure, making it easier to create dynamic and scalable applications.

| Sass |
|:----:|
|![Sass](/images/sass.jpeg)|


Sass is an extension of CSS that introduces features like variables, mixins, and nested selectors. These features make your CSS code more modular, reusable, and maintainable.
Code organization: Sass allows you to split your CSS code into separate files and then import them into a single file for compilation. This makes it easier to manage styles across different components and improves collaboration within your team.

**Sass provides**
* Reusability and modularity: Sass enables you to define variables and mixins, which can be reused throughout your project. This promotes consistent styling and reduces duplication, resulting in cleaner and more efficient code.

* Nested syntax: Sass supports nested syntax, which mirrors the HTML structure. This nesting helps maintain a logical relationship between your HTML and CSS, making it easier to understand and maintain the styles.

By using Next.js and Sass together, Our team could take advantage of Next.js's powerful features for server-side rendering and routing while leveraging Sass's advanced CSS capabilities for improved code organization, reusability, and maintainability. This combination offers a robust and efficient development experience, resulting in a high-quality web application.

### Design:lipstick:
Before building our application we first had to create a design (I didn't participate in the creation :trollface: ) But I was tasked to create some of the pages. Because we all lacked experience in NextJS we had to figure some stuff out on the way.

My first task was to create the plants page.
|Design|
|:----:|
|![Pagina](/images/plantpagina.png)|

This was the design I was given. First I had to create the necessary route for the plants page.

NextJs uses file-based routing, meaning that the file structure reflects the URL structure of your application. For instance I used it like this

|Route|
|:----:|
|![Route](/images/route.png)|

Basically meaning that if you were to navigate to `/plants` it would load the `page.js`