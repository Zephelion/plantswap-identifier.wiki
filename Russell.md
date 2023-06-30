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

I ended up wrapping the component in motion container like this

```javascript
<MotionContainer>
    <button className={Styles.next} onClick={() => clickFunction(3)}>{label}</button>
</MotionContainer>
```

## Week 4
### Swapping
The next thing on the bucket list was to create the actual swap component.

```javascript
export const Swap = ({
    formDetails,
    formTips,
    image,
}) 
```

I first collect all the necessary data in order to make the swap work.
Before getting on the page I run this line of code.

```javascript
const [plants, setPlants] = useState([]);
const [chosenPlant, setChosenPlant] = useState({});
const [isLoading, setIsLoading] = useState(false);

const fetchPlants = async (search = '', isTaken = 'false') => {
    const data = await axios.get('/api/plants', {
        params: {
            search,
            is_taken: isTaken,
        }
    })
    return data.data
}

useEffect(() => {
    (async () => {
        setIsLoading(true)
        const { data } = await fetchPlants()
        setPlants(data)
        setIsLoading(false)
    })()
}, []);

console.log(chosenPlant)
```

This code initializes state variables for `plants`, `chosenPlant`, and `isLoading`. It fetches the available plants data when the component mounts using the fetchPlants function and stores the data in the plants state. The loading state is updated during the data fetching process.

```javascript
	return (
        <>
            <div>
                <div className={styles.heading}>
                    <div className={styles.title}>
                        <h1>Doneren/ruilen</h1>{plants.length > 1 ? <span>({plants.length} planten beschikbaar)</span> : <span>({plants.length} plant beschikbaar)</span>}
                    </div>
                    <p>Selecteer een plant waarmee u wilt ruilen</p>
                </div>
                {isLoading ? <LoadingSpinner /> : <ul className={styles.container}>
                    {plants.map(plant => (
                        <Plant key={plant.id} name={plant.name} image={plant.image} id={plant.id} chosenPlant={setChosenPlant} />
                    ))}
                    </ul>
                }
            </div>

            <SwapComponent chosenPlant={chosenPlant} name={formDetails} image={image}/>
        </>

	)
```
This component renders a section with a heading, a list of plants, and a `SwapComponent`. The list of plants is conditionally rendered based on the loading state (`isLoading`). When a plant is selected, the `setChosenPlant` function is called to update the chosenPlant state.

The SwapComponent is responsible for displaying the selected plant and facilitating the swap process.

`SwapComponent`

```javascript
import Styles from './styles.module.scss'
import Button from '@/components/common/button'

const Swap = ({chosenPlant, name, image}) => {
  return (
    <section className={Styles.container}>
        <div className={Styles.inner}>
            <div className={Styles.plant}>
                <div className={Styles.image}>
                    <img src={image.src} alt={name} />
                </div>
                <span>{name.latin_name}</span>
            </div>

            <div className={Styles.icon}>
                <img src="/icons/swap.svg" alt="swap" />
            </div>


            <div className={Styles.chosen}>
                <div className={Styles.image}>
                    <img src={chosenPlant.image} alt="" />
                </div>
                <span>{chosenPlant.name}</span>
            </div>
        </div>
        { chosenPlant ? <Button buttonId="swap" label="Swap!" /> : null}
    </section>
  )
}

export default Swap
```

Above is the swap component where I am taking the `chosenPlant, name, image` 
After all the coding the swap component is implemented like this.

|Swap component|
|:---:|
|![Swap](images/Results%20(1).png)|

whenever a user would click on an available plant the component will render based on the state.

If you are curious about the styling you can check the commit :trollface:

### Redesign
The redesign project aimed to improve the user experience and visual appeal of our existing application. We followed a systematic approach, starting with an in-depth analysis of user feedback, usability studies, and market trends. This research phase allowed us to identify pain points, gather insights, and understand user expectations.

I was tasked to implement the redesign of the home page and rework the footer.

|Home page|
|:----:|
|![Home](images/Home.png)|

This is how it ended up looking if you are curious about the code you can check the commit :eyes: 



## Week 5
The final week were I focussed on making the application responsive on some parts. I used media queries in order to achieve that.

Media queries are a feature of CSS (Cascading Style Sheets) that allow web developers to apply different styles or rules to a webpage based on specific characteristics of the device or viewport where the webpage is being displayed. Media queries enable responsive web design, which ensures that web content is displayed optimally across various devices and screen sizes.

How did I apply it?

```css
@media (min-width: 730px) {
  main {
    padding: 4rem;
    padding: 8rem;
    padding-bottom: 10rem;
  }
}
```

I am basically telling the code to be executed at a width of 730px or bigger.
This is how it ended up looking.

|Home page Deskstop| Form |
|:----:|:----:|
|![Deskstop](images/Home%20laptop.png)|![Deskstop](images/Form.png)|

## Reflection
Over the course of the past five weeks, I embarked on an exciting trajectory to develop an application called "PlantSwap" using Next.js. This trajectory has been a transformative journey, filled with valuable experiences and learning opportunities.

During the first week, I laid the foundation for PlantSwap by gaining a solid understanding of Next.js. I familiarized myself with the framework's core concepts, including server-side rendering and routing. This knowledge formed the building blocks that allowed me to create dynamic and responsive web pages.

In the subsequent weeks, I delved deeper into Next.js's advanced features to develop the functionalities required for PlantSwap. I implemented created various user components and learned how to keep code clean and "scoped"

The third and fourth weeks were dedicated to integrating a database into PlantSwap although I wasnt heavily involved in the backend I was still responsible for some of the UI components belonging to it.

Reflecting on the completion of this trajectory, I am extremely proud of the accomplishments I have achieved. Building PlantSwap with Next.js has not only provided me with practical web development skills but has also allowed me to explore the potential of creating a community-driven platform centered around plant enthusiasts for the Buurtcampus Oost.

### Wafs
Because we used NextJS our application wasnt really build from "scratch" but we did build it from upon it using NextJS different frame works and using my general Javascript knowledge.

### CssToTheRescue
I didnt experiment with the possibilities of css

### PWA
I didnt implement PWA part of the application but another teammember did

### Real time
Due to time constraint we didnt implement the real time part

### Browser technologies
While this wasnt my main focus I did make sure to use semantic HTML in order to make some of the element tabbable but another teammate went more in depth.







