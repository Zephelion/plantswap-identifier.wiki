# Project Documentation

For The Final project of the Minor Web Design & Development my team was given the task to create an web application for the "Buurtcampus Oost". The web applicaton was supposed to be a plant identification tool that would allow users to identify plants so they can add them, including their latin name, to the database and trade them for another plant if they wanted too.

In this document I will be documenting my process and the things I have learned and applied during the project. Startting with the first week of the project.

!!!warning Warning
    Not all code is included in the code examples. Only the code that is relevant to the component is included. The full code can be found in the codebase. So things like declerations and imports are not included.

## Week 1

### Meeting
During the first week of the project, we had a meeting with  Mariska Gunsing from Buurtcampus Oost to discuss the requirements and objectives of the project. Maria informed us about the recent addition of a "stekjesbieb" at the campus. The purpose of the stekjesbieb is to allow residents to both take cuttings from the library and contribute their own cuttings. The stekjesbieb serves as a means to connect neighborhood residents with each other, promote sustainable plant care practices, and contribute to a healthier indoor living environment.

Mariska also gave us a lot of freedom in terms of the design and functionality of the application. She did, however, provide us with some guidelines to follow. The application should be able to identify plants, allow users to contribute cuttings and have the color green applied to it.

### User Stories
Based on the meeting, We continued to create user stories to capture the specific needs and expectations of the project stakeholders. User stories provide a user-centered perspective and help guide the development process. These stories outlined the actions that users could perform, such as browsing and selecting cuttings, contributing cuttings, and learning about sustainable plant care.

These user stories are:
| User Story | Description |
| --- | --- |
| As a user, I want to be able to browse the available cuttings so that I can select the ones I want to swap for. | This user story describes the ability to browse the available cuttings. |
| As a user, I want to be able to contribute cuttings so that I can share them with others. | This user story describes the ability to contribute cuttings to the stekjesbieb. |
| As a user, I want to be able to identify plants so that I can learn more about them. | This user story describes the ability to identify plants using the application. |
| As a user I want some information about the Buurtcampus Oost so that I can learn more about the project. | This user story describes the ability to learn more about the Buurtcampus Oost. |

### Technology Stack
| Technology | Image | Use |
| --- | --- | --- |
| NextJS | ![NextJS](./images/nextjs.webp) | Next.js is a React framework that provides a solid foundation for building React applications. |
| SASS | ![SASS](./images/sass.png) | Sass is a CSS preprocessor that allows you to write CSS in a more efficient way. |
| Supabase | ![Supabase](./images/supabase.png) | Supabase is an open source Firebase alternative. It provides a set of tools to help you build a backend for your application. |
| Pl@ntnet | ![Plantnet](./images/plantnet.png) | Pl@ntnet is a plant identification tool that allows you to identify plants using images. |


Next, I set up the codebase using Next.js, Sass, and Supabase(for the second iteration). 
We chose Next.js because it provides a solid foundation for building React applications, which is something we were all willing to learn. React is a JavaScript library for building user interfaces. It is a declarative, component-based library that allows you to break down your UI into smaller, reusable pieces. Also reactivity is a big part of React, which is something we wanted to learn more about.

We utilized this component-based approach to create reusable components for the application's user interface. This approach allowed us to create a modular and maintainable codebase. We created files for our different layouts we have, our form components, different types of buttons, and our navigation. 

All the components have their own folder with a `index.js` file and a `styles.module.scss` file. The `index.js` file contains the component and the `styles.scss` file contains the styling for the component. This way the styling is scoped to the component and we dont have to worry about naming conflicts.

Supabase will not be implemented yet. So more about that later!

#### Benefits
Using a framework like nextjs comes with a lot of benefits.
These are the benefits of using Next.js:
| Title | Description | benefit |
| --- | --- | --- |
| Routing | Next.js provides a file-system based router that allows you to easily create dynamic routes. | We dont have to worry about routing, Next.js does it for us. |
| Server-side rendering | Next.js provides built-in support for server-side rendering and generating static websites. | Next.js automatically optimizes your application for performance by splitting your JavaScript code, so that the user only loads what's needed. |  
| API routes | Next.js provides built-in support for API routes, allowing you to easily create REST APIs. | Next.js allows you to create API routes as a serverless function. Which basically makes this a fullstack framework |
| Eco-system / community | Next.js has a large community and eco-system | Lots of documentation and support from the community. |

### Design
With the user stories in mind, we started working on a quick initial design of the application, because we had to have a prototype ready for the next meeting which was 3/4 days later. 

We started with 3 screens:
| | Home | Plant overview | Plant form |
| --- | --- | --- | --- |
| Description | The home page of the application. | The plant page of the application. | The plant form page of the application. |
| Wireframe | ![Home](./images/intial-design-home.png) | ![Plant](./images/intial-design-plants.png) | ![Plant](./images/intial-design-form.png) |


### Prototype
"fail faster to succeed sooner" we were told during the kickoff of the project. So we had to have a prototype ready the first week. We had a meeting with Mariska on Thursday, so we had to have a prototype ready by then.

We started by creating page for each of the screens we had designed. We used the Next.js `Link` component to create a navigation between the pages. We also created a navigation component that we could reuse on every page.

**Link to prototype 1**
[Prototype 1](https://plantswap-identifier-e85eya7q1-zephelion.vercel.app/)

### Reflections and Feedback:
During the first week, I successfully established a foundation for the project. The meeting with Maria provided valuable insights into the goals of the stekjesbieb project. Creating user stories helped clarify the desired functionalities from a user perspective. The chosen technology stack seemed appropriate for the project's requirements and also very easy to maintain. not everyone in the team had experience with React, so we had to learn it on the fly.

Our second meeting with Mariska was a day earlier from the schedule, so we had to work a bit faster and that also meant that our first prototype was a bit rushed. Which is not that bad, because we can still get feedback and improve on it.

Mariska liked the use of our color and the use of the cards to display the plants. She also liked the overview page and the ability to search for plants. She did not have more feedback for us after that.

We ourself did have some feedback for ourself. We wanted to improve the navigation and the form. We thought the navigation being the same size as the action button was a bit weird. And the navigation itself maybe had to many options. So we decided to iterate on them next week as well as the form, which had not been designed yet.

## Week 2

In the second week of the project, we focused on improving the prototype and also the design of the application. We implemented the design feedback we gave ourself last week.

### Design

The form design wasnt really thought out yet so far, so this week we added the design for the form.
We also changed the navigation a bit so the action buttons stand out more.

| | Scan Foto | Form Details | Select Swap |
| --- | --- | --- | --- | 
| Description | Scan or make a foto of the plant | Fill in the plants details | Select a swap option |
| Design | ![Scan Foto](./images/prototype-2-form-scan.png) | ![Form details](./images/prototype-2-form-details.png) | ![Select swap](./images/prototype-2-form-swap.png) |


### Development
My focus was on expanding the application's functionality. Multiple layouts were created for different pages to accommodate various content and optimize the user experience. These layouts aimed to provide a container for the content of a certain page we designed.

#### Images
To tackle a optimization problem early i applied a Image component from Next.js to all the images. This component automatically the images for the web by automatically using lazyloading and resizing. you can also use a placeholder image while the image is loading. This way we can optimize the performance of the application.

The component looks like this:
```jsx
<Image src={img.src} alt={`Alt text for ${img.name}`} placeholder="/images/cover.svg"/>
```

#### Layout system
To set up this layout system, I created a Baselayout file. this component holds the bare minimum of the layout. It holds the html[nl] and body tag.
After that I created a MainLayout file. This component holds the metadata and navigation. This way we can reuse the navigation on every page.

And before the page itself the last component is the scoped layout component. This component holds the layout a page. When you add a layout.js(x) to a directory Next will automaticly use that layout for that page. 

An example for the layout system looks like this:
```jsx
// base-layout.jsx

// The children prop is the content of the page
export default function BaseLayout({ children }) {
    return (
        <html lang="nl">
            <body>
                {children}
            </body>
        </html>
    )
}
```

```jsx
// main-layout.jsx
export default function MainLayout({ children }) {
    return (
        <>
            <main>
                {children}
            </main>
            <Footer />
        </>
    )
}
```

```jsx
// app/layout.jsx
export const metadata = {
    title: "Plantswap",
    description: "Doneer en ruil planten met je buren",
    manifest: "/manifest.json",
}

export default function RootLayout({ children }) {
    
    return (
        <BaseLayout>
            {children}
        </BaseLayout>
    )
}
```

```jsx
// app/page.jsx

export default function Home() {

    return (
        <MainLayout>
            <Header>
                {/* content */}
            </Header>

            <section>
                {/* content */}
            </section>
        </MainLayout>
    )
}
```

#### Form Steps
To facilitate the identification of plants, I worked on creating components for the plant identification form. This involved writing code examples to illustrate the usage of these components. By breaking down the form into reusable components, the development process became more efficient, and the codebase became more modular and maintainable.

#### Progress bar
Additionally, I implemented the progress bar functionality, which visually indicated the user's progress in completing the plant identification form. To explain this feature, I included a code example that demonstrated how to update the progress bar based on the user's input. The progress bar served as a helpful visual aid for users, allowing them to track their progress and providing a sense of accomplishment.

On the form page all the steps from the form are added to a list, the list is then passed to the progress bar component. The progress bar component then calculates the progress based on the current step and the total amount of steps.

When a user clicks on a step in the progress bar, the form will jump to that step. This is done by passing a function to the progress bar component. This function will then update the current step in the form and render the correct step based on the number.

```jsx
// app/plants/new/index.jsx

export default function NewPlant() {

    // steps array declarations
    const [steps, setSteps] = useState([]);
    const [activeStep, setActiveStep] = useState(1);

    // When the component is mounted to the DOM, set the steps
    useEffect(() => {
        setSteps([
            {
                title: "Foto",
                description: "Scan de foto van de plant",
                activeStep: 1,
                component: <ScanFoto setFotos={setFotoResults} updateStep={setActiveStep} setGlobalImage={setImage} globalImage={image} setUploadImg={setUploadImg}/>
            },
            {
                title: "Resultaten",
                description: "See the results of the scan",
                activeStep: 2,
                component: <FotoResults results={fotoResults} updateStep={setActiveStep} identifiedPlant={identifiedPlant} setIdentifiedPlant={setIdentifiedPlant} />
            },
            {
                title: "Details",
                description: "Fill in the form with the results data",
                activeStep: 3,
                component: <Details setDetails={setFormDetails} formDetails={formDetails} updateStep={setActiveStep} identifiedPlant={identifiedPlant} />
            },
            {
                title: "Tips",
                description: "Fill in the form guidelines",
                activeStep: 4,
                component: <Tips setTips={setFormTips} formTips={formTips} updateStep={setActiveStep} />
            },
            {
                title: "Ruilen",
                description: "Swap view",
                activeStep: 5,
                component: 
                <Swap formDetails={formDetails} formTips={formTips} image={image} uploadImg={uploadImg} updateStep={setActiveStep} />
            }
        ])
    }, [])

    return (
        <MainLayout>
            <section className={styles.form}>

                {/* Include the progressbar */}
                <ProgressBar
                    count={steps.length}
                    steps={steps}
                    setActiveStep={setActiveStep}
                    activeStep={activeStep}
                />

                {steps.map((step, index) => {
                    if (step.activeStep === activeStep) {
                        {/* Form content */}
                    }
                })}
            </section>
        </MainLayout>
    )
}

```

```jsx
// app/components/progress-bar.jsx

export const ProgressBar = ({ activeStep, setActiveStep, count, steps }) => {
    return (
        <nav className={Styles.progress}>
            <ul>
                {/* For each of the steps there will be a button added dynamically */}
                {steps.map((step, index) => {
                    return (
                        <li
                            key={index}
                        >
                            <button
                                className={`${Styles.step} ${active ? Styles.active : ''} ${current ? Styles.current : ''}`}
                                onClick={() => setActiveStep(number)}   
                                aria-label={`${step.title}, stap ${number} van de ${count}`}
                            >
                                {number}
                            </button>
                        </li>
                    )
                })}
            </ul>
        </nav>
    )
}
```

#### Image upload issue(Fixed)🔨
During the development of the identifier component i had an issue with sending the image to the backend route.
Everytime I made a reuest to the corresponding route, the image would be undefined. This was due to the fact that the image was not being sent with the request. I tried to fix this with multer and formidable, but this did not work.

To fix this issue I had to use the FormData API and append the image to the formdata. And on the backend route i had to manually parse the formdata and get the image from the request by creating a new buffer from the image data. this fixed the issue.

```js
export async function POST(req, res) {
    const reqFormData = await req.formData();
    const file = reqFormData.get("image");

    const stream = file.stream();

    const chunks = [];
    for await (const chunk of stream) {
        chunks.push(chunk);
    }

    const buffer = Buffer.concat(chunks);

    const form = new FormData();
    form.append("images", buffer, file.name);

    // request to the plantnet api
}
```

### Feedback
This week we also had a code/design review session. During this session we had our coach, Joost Faber, have a look at our code and design. He gave us some feedback on the code and design. The feedback was mostly positive, but he did give us some pointers on how to improve the code and design.

Because we were using nextjs/react our code was mostly already structured in components. But there were some components that could be split up into smaller components. This would make the code more modular and easier to read.

For the design, we shouldget rid of the lorem ipsum asap, because that ruins the realness of the design. We should also add some UI States to the design, like error states, loading states, etc. This would make the design more complete and realistic.

The form design can also use some work. The swap view is not very clear and could be better. We Also had to look at the use of our color palette.

### Reflection
Week 2 focused on enhancing the application's functionality and refining the user interface. The creation of multiple layouts allowed for better organization and presentation of content. The development of reusable components for the plant identification form improved code modularity and reusability.

The code review provided an opportunity to assess the quality of the codebase and identify areas for improvement. The design review allowed for a critical evaluation of the application's user interface and provided valuable feedback for further development. The next thing to do is to implement the feedback and continue working on the application's functionality.

## Week 3

During the third week, the focus shifted towards implementing the necessary operations like selects and inserts using Supabase to make the application more dynamic and provide more content. Creating search functionality, and refining the plant identification feature.

We are als working on a new iteration of the design and implementing it in the application.

### Design

The form could still use some work so we desided to switch it up a little to make it look more profrssional and clean. We also added some UI states to the design to make it more realistic.

| | Scan Foto empty | Scan Foto added | Form Details | Select Swap |
| --- | --- | --- | --- |  --- |
| Description | Scan or make a foto of the plant| Selected Foto and capture | Fill in the plants details | Select a swap option |
| Design | ![Scan Foto](./images/prototype-3-form-scan.png)  | ![Scan Foto](./images/prototype-3-form-scan-capture.png) | ![Form details](./images/prototype-3-form-results.png) | ![Select swap](./images/prototype-3-form-swap.png) |


We also removed the greenish background and just made it white and have green accents.

We tought it would be nice to add some filter while searhcing for plants. this way you maybe cant swap for the plant, but you cn still read information about it. or the other way around. Maybe you only want to see the plants that are available for swapping.

Overall The design has a more sleek and clean look to it. 

| | Home | Search | Plant Details |
| --- | --- | --- | --- |
| Description | Home page | Search for plants | Plant details |
| Design | ![Home](./images/prototype-3-home.png)  | ![Search](./images/prototype-3-search.png) | ![Plant details](./images/prototype-3-details.png) |

### Development
To implement the use of Supabase in Next.js, I added the `@supabase/supabase-js` package to the project. This allowed me to use the Supabase client in the application. I then created a `supabaseClient.js` file in the `lib` folder to initialize the Supabase client. This file can then be imported into any component that needs to use the Supabase client.

!!! note API KEY
    The Supabase client is initialized with the Supabase URL and the Supabase service key. These values can be found in the Supabase dashboard.


The use of the supabase client looks something like this:

```js
// lib/supabaseClient.js

import { createClient } from '@supabase/supabase-js'

const API_URL = process.env.NEXT_PUBLIC_SUPABASE_URL;
const API_KEY = process.env.NEXT_PUBLIC_SUPABASE_KEY;
export const supabase = createClient(API_URL, API_KEY);
```

```js
// src/app/api/plants/route.js

import { supabase } from '@/../lib/supabaseClient';

export async function GET(req) {

    const { data, error } = await supabase
        .from('plants')
        .select('*');

    // return data
}
```

The search functionality was implemented to enable users to find specific types of cuttings based on their preferences. This involved creating a search component and integrating it with the Supabase queries. Users could input search criteria, and the application would dynamically retrieve relevant cuttings based on the provided information.

In the api route we check if the query parameter `search` is present. If it is present we use the `ilike` operator to search for the query in the `name` column. This could also be expanded to search in other columns.
If the query parameter is not present we return all the cuttings.

```js
export async function GET(req, res) {
    const url = new URL(req.url);
    const search = url.searchParams.get('search');
    if(search) {
        const { data, error } = await supabase
        .from(TABLE_NAME)
        .select('*')
        .ilike('name', `%${search}%`);

        // return search results
    } else {
        // return all
    }
```

In parallel, I focused on refining the plant identification feature. This involved creating the necessary components to facilitate the identification process and ensuring that the data gathered from users' input was correctly passed to the subsequent components. By connecting all the form components and passing data appropriately, the application provided a seamless user experience, guiding users through the identification process.

I also set up the other api routes like getting a singular plant and a featured plants(5 latest) so my teammates can use the data for their components as well.

**Link to prototype 2**
[Prototype 2](https://plantswap-identifier-61g96hxar-zephelion.vercel.app/)

!!! warning Bug
    The search functionality will not work if one of the filters is not selected

### Feedback
This week we had another meeting with our client and we also had a code review and design review.

The feedback from mariska was that she really liked the new design and that it was a lot more of a relaxed layout. The attention to detail like adding loading states was a big plus. One thing she would like is to make it clearer that the user can click the plant cards. But overall she was very happy with the design.

During the code review, I didnt really receive any feedback on the code. The code was well structured and easy to read. The only thing that was mentioned was maybe that instead of using supabase we should use the already utilized Hygraph API. The client Mariska is already familiar with the system and also has benefits in terms of image transformation.

We also discoverd a weird bug where switching from the home page to the plants overview page and then using the back button would result in the url updating, web application freezing on the same page. A tab close and reopen would fix this issue. Butt hat is something we have to fix.

For the design review we got feedback for the visual hierarchy of the application and the form. The form was very clear, but it was just a simple form where information had to be filled in. Maybe we could make it interesting was the feedback aimed at us. The visual hierarchy was also not really clear and we also should be able to draw a line from the heading to the content and navigation. This should all be aligned properly.

And the last feedback i got as bout the scanning component. The feedback was that when taking a foto or uploading a foto, the selected foto was very small. See [Scan Foto Selected](#design-2). So this is also something to consider in our next iteration.

### Reflection
Week 3 marked significant progress in implementing core functionalities of the application. The integration of Supabase allowed for data management and a more dynamic web application. The search functionality provided users with a convenient way to discover specific cuttings based on their preferences.

Refinements made to the plant identification feature improved the overall user experience. By correctly connecting and passing data between components, users could seamlessly progress through the identification process. 

I am probably going to use the Hygraph API instead of Supabase. This is because Mariska is already familiar with the system and if there is a time to do it it would be now. Because the image save functionality is not yet implemented in supabase.

The feedback talked about the form and its simplicity. I also think we can make it more interesting by adding some animations and maybe a more fun way to fill in the form, but i dont really know if we have enough time for that.

## Week 4: todo: final design, hygraph graphQL

### Design
This week we really focused on the overal color use and the visual design of the application and took one last look at our application.

For this "last" design we really wanted a vibrant color scheme that would really pop out. We also wanted to make sure that all content was properly aligned like the feedback that was given. We Also added an intro section about what our application does and how it works. This was also a feedback point that was given to us. I also simplified the selected foto screen so that the selected foto would be bigger. See [Scan Foto Selected](#design-2).

So these are the last design changes we made:
| | Home | Plant Detail | Scan Foto | Results |
| --- | --- | --- | --- | --- |
| Updates | Added intro section and about section with directions | Added Blocks for the plant information and removed nav for more space at the bottom | Made the selcted image bigger and removed foto info | Moved title to next to the image |
| Design | ![Home](./images/prototype-4-home.png) | ![Plants](./images/prototype-4-details.png) | ![Scan Foto](./images/prototype-4-form-scan.png) | ![Results](./images/prototype-4-results.png) |

### Development
For the development this week, I focused on replacing Supabase with Hygraph as the database solution. The reason for this is that the client Mariska is already familiar with the system and that system also has content in it. So it would be a waste to not use it.
I asked my coach to make a clone off the real hygraph system, so I could go and test it. 

Just like supabase, hygraph uses a client that can be called in different files. So I created a `GraphQLClient.js` file that would export the client. This client is then used in the different files to query the data.

A good thing about hygraph is that they supply two different clients. One for reading only and one for mutations. The read only is a bit faster than the mutations one, so I used the read only client for queries on the overview/detil page and the mutations client for form submissions.

The client looks like this.
```js
// GraphQLClient.js

import { GraphQLClient } from 'graphql-request';

const API_URI = process.env.NEXT_PUBLIC_HIGHRAPH_URI;
const API_URI_MUTATION = process.env.NEXT_PUBLIC_HIGHRAPH_URI_MUTATION;

export const hygraph = new GraphQLClient(API_URI);
export const hygraphMutation = new GraphQLClient(API_URI_MUTATION);
```

Hygraph uses GraphQL to query the data, which I am familiar with, but not really a fan off, because it is not really easy to read and just looks really messy. That for me is one of the downsides of using Hygraph.

Here is a comparison of how we used to query data with supabase and how we do it now with Hygraph.

```js
// supabase

const { data, error } = await supabase
  .from('users')
  .select('*')
  .eq('id', 1)
```

```js
// hygraph

const { stekjes } = await hygraph.request(
    `
    query GetStekjesQuery($search: String, $available: Boolean) {
        stekjes(
            // query fiilter and order
        ) {
            // columns to return
        }
    }                   
    `,
    {
        search,
        available,
    }
);
```
You can see that the supabase query is a lot easier to read and understand than the hygraph query. The supabase uses function chaining to build the query, while the hygraph query is just a string.

Another huge free benefit is that hygraph has a built in image transformation system. This means that you can transform the image to a different format or size. This is really handy for us, because we can transform the image to a webp format and make it smaller in size. This will make the application load faster.

You can do this by selecting the image like this
```js
`
    query GetStekjesQuery($search: String, $available: Boolean) {
        stekjes(
            // query fiilter and order
        ) {
            fotos {
                url(transformation: { 
                    document: { 
                        output: { format: webp } 
                    } 
                })
            }
        }
    }                   
    `,
    {
        search,
        available,
    }
`
```

### Feedback and reflection
Week 4 was dedicated to refining the visual aspects of the application, migrating to Hygraph, and addressing performance-related issues. The redesigned visual theme improved the overall aesthetics and user experience of the stekjesbieb application.

The migration from Supabase to Hygraph provided enhanced performance and scalability, aligning better with the specific requirements of the project. Addressing performance issues resulted in improved loading times and a more responsive user interface.

The code review this week was all about checking out the performance of the application to check it out heading into next week.

During the Design review we got some feedback about the alignment of our form. It would maybe be a better look if the label was aligned with the content of an input instead of the input itself. So That was something we could look into.
What was also very annoying was that the application still had the bug from last week.

So the most important points to look at for the final week are:
- Try to fix the bug
- Look at the alignment of the form inputs
- Look at the performance of the application and run it in lighthouse


## Week 5: todo: performance, browser,tech 

In the final week of the project, the focus was on adding essential features to enhance the application's usability, conducting accessibility testing, fixing the navigation bug and performing code cleanup.

### Development

#### Device detection
Before working on the bug, i wanted to update the scan foto component a bit more by adding feature/device detection. This way we can show a different layout to the user depending on what device they use. Mobile or desktop.

| Mobile | Desktop |
| --- | --- |
| ![Mobile](./images/form-mobile.png) | ![Desktop](./images/form-desktop.png) |


#### Bug
I finally figured out what th issue was for the navigation issue. When making components in next.js the components are automatically server components, meaning they run on the server. If you want to make fetches or have some form of interaction you have to create another component and put `"use client"` at the top of the component, making it a client component. 

!!! warning Page components
    Page components should always be server components. When you make the page components client components, there can be some issues with the routing. So always make sure that the page components are server components. and there are no `"use client"` at the top

After fixing the navigation issue, I started to check the accessibility of the application. I used the lighthouse tool to check the accessibility of the application. The results were not that bad, but there were some things that could be improved.

#### Accessibility
I made necessary updates, such as adding appropriate ARIA labels and ensuring all interactive elements were properly tabbable for users who rely on screen readers or assistive technologies.

I also Added a skip to navigation link. Usually this is a skip to content link, but because our navigation is at the bottom of the page, I decided to make it a skip to navigation link. these buttons are not visible on the page, but are visible when tabbing through the page.

| Skip to navigation | Skip to content |
|--------------------|-----------------|
| ![skip to navigation](./images/skip-to-navigation.png) | ![skip to content](./images/skip-to-content.png) |


#### Manifest
To make the web application installable, I added a manifest file to enable progressive web app (PWA) functionality. This allowed users to install the application on their devices. The only thing is missing right now, but could maybe still be added is a service worker to make the application work offline partially.


#### Code Cleanup
Code cleanup was performed to remove any unnecessary console logs and ensure a cleaner codebase. Console logs, which are often used during development for debugging purposes, can impact the performance of the application if left in the production code. Removing them contributed to a more streamlined and optimized application. I also removed any unused imports and variables to further improve the codebase and ensure that the application was maintainable.

#### Testing
I conducted a final round of testing and ensured that the application met all the required functionalities and quality standards.
I also checked the scores on lighthouse and the scores were pretty good. The only thing that was a bit lacking depending on the page, was the performance score. 

| | Performance |
|---|---|
| Home | ![home performance](./images/lighthouse-home.png) |
| Plants overview | ![plants overview performance](./images/lighthouse-plants.png) |
| Plant Details| ![plant details performance](./images/lighthouse-details.png) |

##### image optimization
The issue seems to be that the size of the images were not optimized on pages where there were a lot of images. So i tried to optimize the images a bit more, by setting a standard size, setting the quality lower and adding a placeholder for when the image is loading, but that did not really boost the performance on those pages like i hoped it would.

```js
<li>
    <Image
        src={image.src}
        alt={image.alt}
        width={image.width}
        height={image.height}
        priority={true}
        placeholder={placeholder}
        quality={60}
    />
</li>
```

##### Vision deficiency
I also checked the application with the vision deficiency simulator that is built into microsoft edge. I checked the application with the following vision deficiencies:
- Blurred vision
- Protanopia
- Deuteranopia
- Tritanopia
- Achromatopsia

When testing with the blurred vision, the application was still pretty usable. The only thing that was a bit annoying was that the images were not really clear and "deformed". The text was still kind of readable, but it was not really clear. So maybe it would be a good idea to add a button to increase the font size and image size. The outline when tabbing was visible, but i realized that it could be a bit thicker.

For Protanopia, Deuteranopia, Tritanopia and Achromatopsia the outline on the search input was not really clear, because it already has a border, but on the form inputs it was oke. For other elements the outline was still pretty clear.

**Extra Notes**
| | Image | Note |
|---|-------|--------------|
| Blurred vision | ![blurred vision](./images/home-blurred.png) | Outline and images are not really clear, Smaller text are almost unreadable |
| Tritanopia | ![tritanopia](./images/plants-tritanopia.png) | "Weird" color scheme made the design very cold |
| Achromatopsia | ![achromatopsia](./images/plants-achromatopsia.png)  | Almost cant see the focussed input of the search |


### Reflections and Feedback
Week 5 marked the final stage of the project, with a focus on improving usability, accessibility, and code quality. The addition of PWA functionality and accessibility updates enhanced the overall user experience and ensured that the application was accessible to a wider range of users.

Performing code cleanup resulted in a cleaner and more maintainable codebase. There are still some areas for improvement, such as a bit better optimizing for images and improving performance. However, the application met all the required functionalities and quality standards.

And most importantly, the client was happy with the end result. And she would find it weird if "We some how did not pass the course". Not my words🤷🏿‍♂️


## Conclusion

The minor Web Design & Development as a whole was a tough, but great experience. I also really enjoyed the team(a and b) that I worked with. the communication was great. Although i sometimes wished we kept our project board a bit more up to date, we made up for that with our constant communication through Microsoft Teams and managed to get every core functionality done on time.

The "Meester proef" was a great way to end the minor and apply what we learned from other courses into a real world project.

### What I Applied from other courses

#### Web App From Scratch
From the course Web App From Scratch I applied the following:
- How to work with a server to fetch data from an API and use it in the frontend of an application([Next.js](#benefits))

#### CSS To the rescue
From the course CSS To the rescue I applied the following:
- How to work with CSS variables
- Using new/experimental CSS properties like :has and aspect-ratio
- Writing semantic HTML and having a good structure and keep a Header, Main and Footer layout([Layout](#layout-system))
- Clearing the default styling of elements and making my own styling for elements like radio, search and file inputs([Scan Foto component and search filters](#design-2))

#### Browser Technologies
From the course Browser Technologies I applied the following:
- Very good understanding of Accessibility and how to make an application accessible([ARIA labels, skip to content, etc](#accessibility)) 
- Working with device and feature detection to make sure that the user gets the best experience possible([Feature detection](#feature-detection))

#### Progressive Web Apps
From the course Progressive Web Apps I applied the following:
- How to make a web application installable([Manifest](#manifest))
- How to server side render a web application([Next.js](#benefits))

#### User Centred Design
From the course User Centred Design I applied the following:
- How to conduct user tests and interviews to get feedback on the application([User tests](#meeting) and [Feedback](#feedback))

#### Real Time Web
The use of realtime was not really necessary for this project, so we did not apply any realtime functionalites.

I did have the idea to add a sort of bubble notification if someone added a plant to the archive, but this functionality never made it to the final product.

### Ending
So all in all, I applied a lot of the things that I learned from the other courses into this project. Which shows that the minor was very useful and I learned a lot from it.

As for the project itself, I am very happy with the end result. I think we did a great job at communicating and keeping the client Mariska Happy!

And I am very happy with the end result and so is mariska. So I would say mission accomplished ✅


## Link to final product
[Plant swap web application](https://plantswap-identifier.vercel.app/)