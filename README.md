# Purdue Vegetarian Dining
Find all vegetarian and eggless dining options at the Purdue dining courts.

## The Problem
Every day, I have to look through the Purdue Menus app to find food that I can eat. This gets very tedious as it takes 4 clicks per food item per dining hall. This project aims to solve that by filtering out all options that are not marked as vegetarian and are marked as containing eggs.


## How It Works
![System Diagram](./system-diagram.png)
At it's core, the design of the app is kept intentionally simple. We run a small python server that reads from the external Purdue dining APIs and processes it to only keep items that are marked as vegetarian and not marked as containing eggs. This filtered data is served by the python webserver and read by a JavaScript file on the frontend. The JavaScript reads the JSON data and constructs the frontend UI to display the filtered item list.

## Tech Stack
- Python for the webserver
- HTML/CSS/JS for the frontend UI

## Instructions for running
First, clone the repository. Ensure Python is installed on your system.
```
$ python server.py 
$ open index.html
```
This should open a website on your default browser. Note that in case `python` does not work, try `python3` instead.

![screenshot of app](./running-screenshot.png)

## Project Goal
Create an easy to use website that filters the food options.

The MVP scope is to simply have a website that has the vegetarian+eggless food options at each dining court on a given day.

## Roadmap
- [X] Build MVP
- [X] Ensure the UI is mobile friendly
- [X] Add caching to make the server more efficient

## Demo 
<video src="https://github.com/shahmilav/purdue-veg/demo.mov" width="80%" controls></video>
See a working demo on YouTube [here]().
