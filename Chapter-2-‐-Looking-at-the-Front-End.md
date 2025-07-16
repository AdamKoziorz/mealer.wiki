## Welcome Back!

It has been a while since I have posted a new chapter here, but don't worry - this app is still very much being developed! Hopefully by the end of this year, I would have pushed an MVP to production for people to play around with. For now, there is still much work to be done, but I now can give some more insights as to how I intend to develop the front end of my app.

Here, we will look into why I am choosing the libraries that I am choosing for this project.

## Library Decisions

#### Mapping: MapLibre GL JS + OpenFreeMap

It is kind of ridiculous how much it costs to integrate a map within your app through something like Google Maps or Mapbox, and this app is simply a side project that may not generate the revenue required to use these. This is why I looked toward open source, free solutions for this. The most appealing solution to me is a combination of MapLibre GL JS and OpenFreeMap. MapLibre GL JS will be used to render the tiles that are hosted through OpenFreeMap, whose tiles are based on OpenStreetMap. This gives me just enough functionality that I need in order to enable users to interact with a map using markers. At least for now, advanced map capabilities like navigation and isochrones are not needed, and I am designing this app so that it is as independent from other reviewers as possible. If I'm up to it, maybe I will implement a recommender system based on data from this app alone.

#### State Management: Zustand + React (TanStack) Query

After researching state management libraries, I chose to use Zustand for managing app state and React Query for managing server state. Choosing React Query for managing server state was a no-brainer, as it is trusted by many production apps and provides essential features like caching which sets it apart from every other server state management library. It was a little bit harder to decide on what to use for managing app state, but I ultimately decided to go with Zustand because it appears to be a sweet spot between using something bare bones (like React Hooks) and something complex (like Redux). It is highly favoured among developers, and I prefer its top-down approach to something like Jotai, another great app state management library.

#### Routing: TanStack Router

Despite the popularity of React Router, I have decided to go with TanStack Router for my router. Some of the reasons that motivated me to choose this over React Router was its strong support for type safety and tight integration with React Query. Throughout my research, I have came to appreciate how high quality TanStack is for developers. Furthermore, it seems like React Router has fallen slightly out of favour and has gotten more issues since its developers got "acquired" by Shopify.

#### Forms: React Hook Form + Zod

Both very highly reputable and trusted libraries that will make developing complex forms with input validation much easier. I don't imagine my application will be very form heavy, but there will definitely be some forms and I want to be prepared!

#### A note on Unopinionated Frameworks

You will notice that I have chosen to figure out which libraries to use and make work together as opposed to using an opinionated framework like NextJS or Remix. The simple reason why I went the unopinionated route is because I believe this would throw me deeper into the deep end, which is where I personally believe I am going to learn the most. The more research that I need to do to set something up, the better. 

## Folder Structuring

Honestly, this was probably one of the most daunting things to figure out, considering that the developer experience (DX) is so dependent on how well this is set up. After some struggle (especially with figuring out how to best use TanStack Router's file-based routing with a feature sliced approach), I landed upon the following setup: 

<br>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/d9946351-5022-477c-a502-ccefc96852f2"/>
<br>
<br>

I am a really big fan of this approach because it forces me to establish how this app will provide value to users in layers. This approach will enable effective colocation of my files and make my repository not just maintainable but extensible. I even recently configured ESLint to block imports that break this layering, and it really forces me to think in this approach and help me establish when I might need to refactor things later in the future.  Within these folders, I will have all my typical files like hooks, components, and more. At least for now, I do not intend to create folders for these things unless there is great mental benefits in doing so.

At the end of the day, I believe that any time spent on figuring out where certain things are in a repository is wasted time.

## Implementation Time Frame

With my full time work, it is definitely challenging to get started on the actual development of this app. However, figuring out the tech stack and libraries that I wanted to use was a major bottleneck, as I wanted to really do my research and not regret what I choose later on. Furthermore, as somebody that never really developed something of this calibre before, I didn't exactly realize how many "moving parts" there are to a fully featured production-grade app. Now, it is simply straight coding from here on out. My hope is that I am able to get a very rough UI implemented by the end of July, and then attach this to some sort of rough back end by the end of August. My schedule is as follows:

* Week One: Set up TanStack Router and React Query, learn more about these libraries
* Week Two: Attach the Map UI to a fake back-end, implement some very basic CRUD functionality
* Week Three: App State Management with Zustand, make it look prettier
* Week Four: Add more data fields for a "Restaurant", and create a form
* Weeks Five and Beyond to be determined...

Expect some pushes to this remote repository soon!
