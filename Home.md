## GSoC-Community-Hub

During Google Summer of Code 2023 I worked on the GSoC community Hub project for Rocket.Chat. This project enables building Full Stack Components shippable via NPM with build time and SSR capabilities for Community Builders.

I intend to maintain this wiki as a final report summary of my GSoC work and a quick guide for all future GSoC aspirants.

## Demo Video
Here's a complete demo with all the implementation and behind the scenes details,

<a href="https://www.youtube.com/watch?v=GTiSG0wUa3E"><img width="1440" alt="image" src="https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/c114054b-342d-4857-8c1a-3e02431bf4b6"></a>

## ⭐ Project Abstract

This project designed to provide a ready-to-run hub for engaging and extending their Google Summer of Code (GSoC) communities. It aims to facilitate collaboration, communication, and knowledge sharing among GSoC participants, mentors, and organizations. It’s a place where your community comes and gets excited together!

## 🚢 Deliverables

1. A way to bundle, package and ship full stack components with React 18’s Server Components
2. Reverse engineer how Next.js 13 bundles their code with Server and Client components
3. Providing a way to override styles no matter what way you style your components (Tailwind, Module CSS, SCSS, etc)
4. Building the following components as an example for the community to build upon 
    1. Reddit Posts for community’s top, hot and new posts 
    2. Discord Top Questions for Q&A sessions and community support and to interact with your discord community right from your community hub as a widget!
    3. Twitter component to show top tweets w.r.t hastags
    4. Stack Overflow Questions for technical support and troubleshooting
    5. HackerNews Component for getting to know when your community is the hot news!
    6. Discourse Component for community discussions and issue tracking
    7. Top Blogs Component Hashnode and [Dev.to](http://dev.to/) for sharing knowledge and experience
    8. YouTube Component for showing video tutorials and demos
    9. Twitch Component for live coding and gaming sessions
    10. Calendar Component for keeping track of important events and deadlines and adding them to your Calendar

## 🖥️ Demo of the Components

1. **Hackernews component:**
    1. Description: This component given a tag, fetches the top, new, hot, questions from Hackernews and and shows the data in form of a 2 column grid format
    2. Demo

    https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/367e86d1-3637-40b4-97cf-c5cf195ddf8e 

    3. Installation: 
       
    ```
    npm i @palanikannan1437/rc4-hackernews
    ```
    
    4. How to use this component in your Next.js 13 App dir? 
    
    ```
    import { Hacker } from "@palanikannan1437/rc4-hackernews";
     
    export default async function TimelinePage() {
      return <Hacker id="rocketchat" />;
    }
    ```
    
    5. How about custom styles?
    
    ```
    import { Hacker } from "@palanikannan1437/rc4-hackernews";
    import styles from '../styles/Home.module.css';
     
    export default async function HackernewsPage() {
      return (
        <div className=" d-flex w-100 flex-column align-items-center py-5">
          <h2 className={`m-2 mx-auto w-auto ${styles.title}`}>
            Community at HackerNews
          </h2>
          <Hacker
            id="rocketchat"
            styleOverrides={{
              container: styles.container_hackernews,
              tabsList: styles.tabList_hackernews,
            }}
          />
        </div>
      );
    }
    ```
    
2. **Reddit Posts component:** 
    1. Description: This component given a sub-reddit, fetches the data of the top, hot and new posts at the build time and shows the data in form of a 2 column grid format
    2. Demo

https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/fc9aecd0-3513-46b9-92c7-3c68c3ee7339

3. **Twitter** **Posts component:** 
    1. Description: This component given a user and hashtag, fetches the tweets and creates tabs based on hashtags at the build time and shows the tweets in form of a Masonry grid
    2. Demo

https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/9d62c1df-87b9-43c9-a345-81974c40393e
 
4. **Discord Component:**
    1. Description: This component lives as a embeddable popup in your application! You can easily interact with your community at discord right from the widget!
    2. Demo

https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/fce97be9-7a79-457f-b7de-5d93ce5cf233

5. **Stack Overflow Posts component:** 
    1. Description: This component given a tag, fetches the data of the top, unanswered, hot and new questions from stackoverflow at the build time and shows the data in form of a 2 column grid format
    2. Demo 
https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/9f52b983-2a2f-4317-bfb9-25b044dba0d2

6. **Top Blogs Component:**
    1. Description: This component given a username, fetches the data of the new,top,hot and trending blogs from popular blogging platforms like [Dev.to](https://dev.to/) and Hashnode at the build time and shows the blogs in form of a 2 column grid format
    2. Demo

https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/b9886bb7-cc0d-4fc2-b846-22561b3ff610

7. **Top Contributors/Leaderboard Component:**
    1. Description: This component fetches data from GitHub about your community’s top code contributors given a list of repository names.
    2. Demo

<img width="1048" alt="gsoc leaderboard" src="https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/71512fd2-d655-4d36-858e-3ad33e4550ff">

8. **Discourse Component:**
    1. Description: This component fetches data from discourse about your community’sop code contributors given a list of repository names.
    2. Demo

<img width="1331" alt="discourse component" src="https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/bfade0c8-0774-47ce-ac09-1f863dbc9e4f">

9. **Youtube Component:**
    1. Description: This component given a playlist, fetches the data of the youtube videos and ranks them according to views.
    2. Demo

<img width="431" alt="youtube component" src="https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/0f069a29-d258-4655-9748-7ea259dd526b">

10. **Twitch Component:**
    1. Description: This component given a auth token from twitch, fetches the data of the top videos from a collection, or from a user/org.
    2. Demo 

<img width="600" alt="twitch component" src="https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/15f36177-0a1a-4e2b-ac9f-7c6eb27a31b8">

11. **Calendar Component:**
    1. Description: This component takes event data at build time and shows the events in a Calendar view which can be added to your Google/Outlook calendar or download an iCal file.
    2. Demo 

<img width="1266" alt="calendar component" src="https://github.com/RocketChat/GSoC-Community-Hub/assets/73993394/7902cc19-ced0-4827-8458-8eabb2151690">

## 📚 Documentation for using the above components

The documentation for the above components with their implementations can be found at → [https://rc4community-docs.vercel.app/](https://rc4community-docs.vercel.app/)

## 🧑‍💻 Get in touch with me!

I am a Final year Engineering student at VIT Vellore. I’m a core contributor at [Plane](https://github.com/makeplane/plane) ✈️, a [Gitpod Hero](https://www.gitpod.io/community/heroes) 🍊,an Ex-Jr DevRel 🥑 at Apache DevLake and have been a contributor at Rocket.Chat since August 2022!!