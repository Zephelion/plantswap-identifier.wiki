## Week 1
### Introduction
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
|![Nextjs](images/nextjs.webp)|


Next.js is a React framework for server-side rendering (SSR) and static site generation (SSG) that provides an excellent developer experience.

**NextJS provides:**

* Server-side rendering: Next.js allows you to pre-render pages on the server, which improves performance and ensures search engines can crawl and index your content. This makes your website more SEO-friendly and provides a better user experience.

* Static site generation: Next.js supports static site generation, enabling you to generate static HTML files at build time. This approach is ideal for content-focused websites and helps reduce server load.

* Routing and navigation: Next.js has a built-in routing system that simplifies client-side navigation. It automatically generates routes based on your project structure, making it easier to create dynamic and scalable applications.

| Sass |
|:----:|
|![Sass](images/sass.jpeg)|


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
|![Pagina](images/plantpagina.png)|

This was the design I was given. First I had to create the necessary route for the plants page.

NextJs uses file-based routing, meaning that the file structure reflects the URL structure of your application. For instance I used it like this

|Route|
|:----:|
|![Route](images/route.png)|

Basically meaning that if you were to navigate to `/plants` it would load the `page.js`.

`page.js`

```javascript
import Plants from '@/components/plants-container'
import SearchBar from '@/components/searchbar'
import Heading from '@/components/heading'
import Styles from '@/styles/app.scss'
import Colors from '@/styles/variables.scss'

export default function Home() {
  return (
    <section>
      <Heading />
      <SearchBar />
      <Plants />
    </section>
  )
}

```

within the `page.js` I am importing different components to give the page UI elements. In this case I am importing the `<Heading />`, `<SearchBar />` and the `<Plant />` component. All the components are pretty self explanatory so I am not gonna go in depth. I will go a little bit in depth in the `<Plants />` component

```javascript
import Plant from '../plant-card'
import Styles from './plants-container.module.scss'

const plants = [
    {
        id: 1,
        name: "Aloe Vera",
        image: "https://www.youwish.nl/wp-content/uploads/2021/05/whitelilyaloe.jpg",
    },
    {
        id: 2,
        name: "Snake Plant",
        image: "https://www.youwish.nl/wp-content/uploads/2021/05/whitelilyaloe.jpg",
    },
    {
        id: 4,
        name: "Fiddle Leaf Fig",
        image: "https://www.youwish.nl/wp-content/uploads/2021/05/whitelilyaloe.jpg",
    },
    {
        id: 5,
        name: "Fiddle Leaf Fig",
        image: "https://www.youwish.nl/wp-content/uploads/2021/05/whitelilyaloe.jpg",
    },
    {
        id: 6,
        name: "Fiddle Leaf Fig",
        image: "https://www.youwish.nl/wp-content/uploads/2021/05/whitelilyaloe.jpg",
    },
    {
        id: 7,
        name: "Fiddle Leaf Fig",
        image: "https://www.youwish.nl/wp-content/uploads/2021/05/whitelilyaloe.jpg",
    },
]


const Plants = () => { 
  return (
    <ul className={Styles.container}>
        {plants.map(plant => (
            <Plant key={plant.id} name={plant.name} image={plant.image} />
            // <p key={plant.id}>{plant.name}</p>
        ))}
    </ul>
  )
}

export default Plants
```

The `plants` component is basically the container for all the "plants" hence the plural with this component I made a dummy array and used the `map` method to loop over a singular `<Plant />` component. In react there is a thing called props. You might be asking what are props?

In React, "props" (short for properties) are a way to pass data from a parent component to its child components. Props are used to make the child components dynamic and reusable, as they can receive different data values from their parent components.

In the `<Plant />` component I am passing 2 properties that are called `name` and `image` now I can use the data from the dummy array in the child component ( `<Plant />` ).

Next I applied some styling to the `<Plant />` component and that was it if you are curious for the styling you can check the commit.

### Details
Next I worked on the details page.
This was the design I had to make
|Details|
|:----:|
|![Route](images/Detail.png)|

For this I made a new route within the plants directory called plant and created a `page.js`.

```javascript
import Styles from './page.module.scss'
import Information from '@/components/information'
import BackButton from '@/components/back-button'
import { Suspense } from 'react'
import Loading from './loading'


const page = () => {
  return (
    <h1>Individuele plant</h1>
    <>
      <Suspense fallback={<Loading/>}>
        <figure className={Styles.cover}>
          <img src="/images/cover.svg" alt="Aloe Vera" />
        </figure>
        <section className={Styles.information}>
          <Information />
        </section>
      </Suspense>
      <BackButton />
    </>
  )
}
```

`<Information />` is imported from the `@/components/information` file. It represents a component responsible for displaying information.
If you are curious for the styling you can check the commits :eyes:.

### Summary
Thats all I did for this week created the plants overview page and created a details page

## Week 2

### Transitions
To make the application feel a bit smoother I had to implement page transitions whenever a user switches route.

I ended up using a package called `Framer Motion`.

```javascript
<motion.div
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    transition={{ duration: 0.5 }}
    exit={{ opacity: 0 }}
>
    <section className={styles.intro}>
        <Heading />
        <div>
            <h2>Planten</h2>
            <a href="/plants">Bekijk alle &gt;</a>
        </div>
        <ul>
            {plants.map((plant, index) => (
                <PlantCard key={index} plant={plant} image={plant.image} name={plant.name} />
            ))}
        </ul>
        <h2>Hoe werkt het?</h2>
        <List>
            <ListItem>Lorem ipsum</ListItem>
            <ListItem>Lorem ipsum</ListItem>
            <ListItem>Lorem ipsum</ListItem>
        </List>
    </section>
</motion.div>
```

The `motion.div` component from Framer Motion is used to create an animatable div element. It has `initial`, `animate`, `transition`, and `exit` properties defined.

The `initial` property sets the initial state of the component when it mounts, setting the `opacity` to 0 (completely transparent).
The `animate` property defines the target state of the component during animation, setting the `opacity` to 1 (fully opaque).
The transition property specifies the `duration` of the animation as 0.5 seconds.
The exit property defines the state of the component when it unmounts, setting the `opacity` to 0 (completely transparent).

I then place the section within the `motion.div` in order to make it feel smooth.

## Week 3
### Results component
After identify the plant I was tasked to create the result component.

```javascript
export const FotoResults = ({ results }) => {
      const [activePlantId, setActivePlantId] = useState(null);

      return (
        <ul>
            {results.map((result => {
                const activePlant = result.gbif.id === activePlantId;
                console.log(activePlant);
                console.log(activePlantId);
                return <Result
                    key={result.gbif.id}
                    id={result.gbif.id}
                    name={result.species.scientificName}
                    image={result.images[0].url.m}
                    score={Math.round(result.score * 100)} 
                    setActive={setActivePlantId}
                    active={activePlant}
                />
            }))}
        </ul>
    );
};
```
The component receives a prop called `results` and renders a list of `Result` components based on the data provided in the results array.


The component uses the `useState` hook to declare a state variable called `activePlantId` and a function `setActivePlantId` to update that state.

Inside the component's return statement, an unordered list `<ul>` is rendered.

The results array is mapped over using the map function to create a list of `Result` components.

For each result in the results array, a series of operations is performed.

The activePlant variable is assigned a boolean value based on whether result.gbif.id matches the activePlantId state.

Two console.log statements are used to log the value of activePlant and activePlantId for debugging purposes.

A Result component is rendered with the following props:

* key is set to `result.gbif.id` to provide a unique identifier for React.
* id is set to `result.gbif.id` to pass the ID of the result.
* name is set to result.species.scientificName to provide the scientific name of the species.
* image is set to result.images[0].url.m to provide the URL of the first image in the images array.
* score is set to Math.round(result.score * 100) to calculate and provide a rounded score.
* setActive is set to the setActivePlantId function to allow the Result component to update the activePlantId state.
* active is set to the value of activePlant to determine if the current result is active or not.
* The mapped `Result` components are rendered inside the `<ul>`.

The design I was given for the result component.
|Result design|
|:----:|
|![Result](images/Results.png)|

When a user clicks on a result component the card is supposed to get some kind of active state and the next button needs to appear. So how did I handled it in NextJS?.

```javascript
<Result
    key={result.gbif.id}
    id={result.gbif.id}
    name={result.species.scientificName}
    image={result.images[0].url.m}
    score={Math.round(result.score * 100)} 
    setActive={setActivePlantId}
    active={activePlant}
/>
```

I first pass all the necessary props to the results component as I stated before.

`Result component`

```javascript
import Styles from './styles.module.scss'



const Result = ({id, name, image, score, active, setActive}) => {

  const handleActive = (e) => {
    e.preventDefault();
    setActive(id)
  } 

  const styles = Styles.result + (active ? Styles.active : "");
  return (
    <li className={styles} onClick={(e) => handleActive(e)}>
      <p>{name}</p>
      <div className={Styles.information} >
          <img src={image} alt="placeholder image" width={140} height={100} />
          <div>
              <p>{score}% match.</p>
          </div>
      </div>
    </li>
  )
}

export default Result
```
The component defines a function named `handleActive`, which is called when the li element is clicked. It prevents the default click behavior and calls the `setActive` function with the `id` prop as the argument. This function is responsible for updating the active plant ID.

The `styles` variable is defined using the `Styles.result` class name. It is concatenated with the `Styles.active` class name if the active prop is true. This allows for conditional styling based on the active state of the component.

Voila thats how to result components gets an active class.

In order to make the next button appear I am checking if there is an activePlantId

```javascript
const [activePlantId, setActivePlantId] = useState(null);

{activePlantId ? <NextButton clickFunction={updateStep} /> : null}
```

I then pass a prop called `clickFunction` that handles the multi form.

```javascript
import Styles from "./styles.module.scss";

const NextButton = ({label = "Doorgaan", clickFunction}) => {
  return (
    <button className={Styles.next} onClick={() => clickFunction(3)}>{label}</button>
  )
}

export default NextButton;
```

and whenever a user clicks on the button the next step will be updated to 3 and based on some conditions the next component will be loaded.