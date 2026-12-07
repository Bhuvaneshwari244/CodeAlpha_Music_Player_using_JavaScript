# 🎵 Custom Music Player – CodeAlpha Internship

![HTML5](https://img.shields.io/badge/HTML5-Structure-orange?logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue?logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-Functionality-yellow?logo=javascript)
![Audio API](https://img.shields.io/badge/HTML5-Audio%20API-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Key Skills:** HTML5 | CSS3 | JavaScript | Audio API | DOM Manipulation | Event Handling | Audio Playback | Media Controls | Progress Tracking | CSS Animations | Gradients | Frontend Development | UI/UX Design

---

## 📌 Project Overview

The **Custom Music Player** is an interactive frontend web application developed as part of **Task 4 of the CodeAlpha Internship**.

The application provides a customized music-listening interface using HTML, CSS, and JavaScript. Instead of relying on the browser's default audio controls, it provides its own playback buttons, song information, progress bar, and animated album artwork.

Users can play and pause audio, move between tracks, monitor playback progress, and seek to a specific position within a song.

This project demonstrates the practical use of JavaScript's Audio API, DOM manipulation, event handling, and CSS animations to build an interactive media application.

## 🎯 Project Objectives

- Develop a custom music player using frontend technologies.
- Understand the HTML5 Audio API.
- Implement play and pause functionality.
- Add Next and Previous track navigation.
- Display current song information.
- Create an interactive audio progress bar.
- Allow users to seek specific positions in a track.
- Animate album artwork during playback.
- Design a visually appealing music player interface.
- Understand event-driven JavaScript programming.

## ✨ Features

### 1. Play and Pause Controls

The music player allows users to start and pause audio playback using custom buttons.

- Play starts the current track.
- Pause temporarily stops playback.
- Playback can be resumed from the paused position.

### 2. Next and Previous Track Navigation

Users can switch between available songs without refreshing the webpage.

- Next moves to the following track.
- Previous moves to the preceding track.
- The current song information and album artwork update according to the selected track.

### 3. Interactive Progress Bar

The progress bar visually represents the playback position of the current song.

It provides two important functions:

- Displays how much of the song has played.
- Allows users to click a position on the bar to seek to that part of the song.

### 4. Dynamic Album Artwork

The album artwork changes according to the currently selected song.

During playback, the album artwork rotates using CSS animation to create a visual music-player experience.

### 5. Dynamic Song Information

The interface displays the title of the currently selected song.

When users switch tracks, the displayed song information updates dynamically.

### 6. Custom User Interface

The application uses CSS animations and gradients to create a modern music-player appearance.

The custom interface replaces the default browser audio controls with a dedicated design.

---

## 🛠️ Technologies Used

### 1. HTML5 – Structure

HTML stands for HyperText Markup Language.

It defines the structure and content of webpages.

**Application in this project:**
- Creating the music player container.
- Defining playback buttons.
- Displaying song information.
- Adding album artwork.
- Creating the progress bar.
- Integrating audio resources.

Example:

```html
<audio id="audio">
    <source src="music/song.mp3" type="audio/mpeg">
</audio>
```

The HTML audio element provides the browser's built-in functionality for loading and playing audio.

### 2. CSS3 – Styling and Animations

CSS stands for Cascading Style Sheets.

It controls the appearance, layout, colors, and animations of webpages.

**Application in this project:**
- Designing the music player interface.
- Styling playback controls.
- Applying gradients.
- Creating album artwork animations.
- Styling the progress bar.
- Adding visual transitions.

**CSS Animation Example:**

```css
@keyframes rotate {
    from {
        transform: rotate(0deg);
    }

    to {
        transform: rotate(360deg);
    }
}

.album-art.playing {
    animation: rotate 5s linear infinite;
}
```

This illustrates how CSS keyframes can create continuous rotation while a song is playing.

### 3. JavaScript – Functionality

JavaScript is a programming language used to make webpages interactive.

**Application in this project:**
- Controlling audio playback.
- Switching between songs.
- Updating song information.
- Tracking playback progress.
- Handling user interactions.
- Updating album artwork.
- Managing playback-related events.

Example:

```javascript
const audio = document.getElementById("audio");

function playMusic() {
    audio.play();
}

function pauseMusic() {
    audio.pause();
}
```

### 4. HTML5 Audio API

The HTML5 Audio API provides browser functionality for playing and controlling audio.

It allows JavaScript to interact with audio elements programmatically.

Important properties and methods:

| Property / Method | Purpose |
|---|---|
| `audio.play()` | Starts audio playback |
| `audio.pause()` | Pauses audio playback |
| `audio.currentTime` | Gets or sets the current playback position |
| `audio.duration` | Returns the total audio duration |
| `audio.paused` | Checks whether playback is paused |
| `audio.addEventListener()` | Responds to audio-related events |

---

## 🧠 Important JavaScript and Web Development Concepts

### 1. DOM Manipulation

DOM stands for Document Object Model.

It represents an HTML document as a tree of objects that JavaScript can access and modify.

Example:

```javascript
const playButton = document.getElementById("play");
```

This selects an HTML element using its ID.

**Application:** Selecting playback controls and dynamically updating song titles, images, and progress indicators.

### 2. Event Handling

Event handling allows JavaScript to respond to actions performed by users or changes in audio playback.

Example:

```javascript
playButton.addEventListener("click", function () {
    audio.play();
});
```

**Application:** Starting playback when the user clicks the Play button.

### 3. Audio Playback Events

The audio element provides events that help synchronize the player interface with actual playback.

| Event | Purpose |
|---|---|
| `play` | Triggered when playback starts |
| `pause` | Triggered when playback is paused |
| `timeupdate` | Triggered as the playback position changes |
| `loadedmetadata` | Triggered when audio metadata becomes available |
| `ended` | Triggered when a track finishes |

Example:

```javascript
audio.addEventListener("timeupdate", function () {
    console.log(audio.currentTime);
});
```

This tracks the current playback position.

### 4. Progress Bar Calculation

The progress bar can be updated by comparing the current playback time with the total duration.

The percentage calculation is:

\[
\text{Progress} =
\frac{\text{Current Time}}{\text{Total Duration}}
\times 100
\]

Example:

```javascript
const progress =
    (audio.currentTime / audio.duration) * 100;
```

This value can be used to update the width of a visual progress indicator.

### 5. Seeking Audio

Seeking allows users to jump to a particular position in a song.

The `currentTime` property can be changed to move playback to a desired position.

Example:

```javascript
audio.currentTime = 30;
```

This moves playback to approximately 30 seconds into the track, provided the audio has loaded and the position is valid.

### 6. JavaScript Arrays

Arrays store multiple values in a single variable.

A music player can use an array of song objects to organize track information.

Example:

```javascript
const songs = [
    {
        title: "Song One",
        source: "music/song1.mp3"
    },
    {
        title: "Song Two",
        source: "music/song2.mp3"
    }
];
```

**Application:** Managing the available songs and identifying the currently selected track.

### 7. CSS Keyframe Animation

CSS keyframes define the stages of an animation.

Example:

```css
@keyframes rotate {
    from {
        transform: rotate(0deg);
    }

    to {
        transform: rotate(360deg);
    }
}
```

**Application:** Rotating album artwork while music is playing.

### 8. Promises and Asynchronous Playback

The JavaScript `play()` method returns a Promise.

A Promise represents the eventual success or failure of an asynchronous operation.

For example:

```javascript
audio.play()
    .then(() => {
        console.log("Playback started");
    })
    .catch(error => {
        console.log("Playback could not start:", error);
    });
```

This is useful for handling situations where the browser blocks playback or an audio resource cannot be played.

---

## 📁 Project Structure

```text
CodeAlpha_Music_Player_using_JavaScript/
│
├── index.html       # Music player webpage structure
├── style.css        # Player styling, gradients and animations
├── script.js        # Audio playback and interaction logic
│
└── README.md        # Project documentation
```

## ⚙️ Installation and Setup

### Prerequisites

- A modern web browser.
- Visual Studio Code or another code editor.
- Git (optional).
- Valid audio files used by the player.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/CodeAlpha_Music_Player_using_JavaScript.git
```

### Step 2: Navigate to the Project Folder

```bash
cd CodeAlpha_Music_Player_using_JavaScript
```

### Step 3: Open the Project

Open the project folder in Visual Studio Code.

### Step 4: Run the Application

Open `index.html` directly in a browser.

Alternatively, use the Live Server extension in Visual Studio Code.

### Step 5: Play Music

Click the Play button to start playback.

Use the custom controls to pause, change tracks, and seek through the current song.

*Make sure the audio file paths referenced by the JavaScript or HTML point to valid audio files.*

## 🧪 How to Test the Application

1. Open the music player in your browser.
2. Check the current song title and album artwork.
3. Click Play to start audio playback.
4. Verify that the album artwork rotates during playback.
5. Click Pause to stop playback temporarily.
6. Click Next to switch to another track.
7. Click Previous to return to the earlier track.
8. Observe the progress bar as the song plays.
9. Click a position on the progress bar to seek through the song.
10. Verify that the song information and artwork update when changing tracks.

## 🌟 Key Learning Outcomes

Through this project, I gained practical experience in:

- Developing interactive frontend applications.
- Working with the HTML5 Audio API.
- Controlling audio through JavaScript.
- Implementing custom media controls.
- Managing multiple songs and track navigation.
- Tracking audio playback progress.
- Implementing audio seeking.
- Understanding DOM manipulation.
- Handling JavaScript events.
- Working with asynchronous playback methods.
- Creating CSS animations and gradients.
- Building dynamic user interfaces.

## 🚀 Future Enhancements

Potential improvements include:

- Volume control.
- Mute and unmute functionality.
- Shuffle and repeat modes.
- Playlist management.
- Random song playback.
- Displaying song duration and remaining time.
- Album and artist information.
- Mobile-friendly responsive controls.
- Audio visualizer.
- Playback speed control.

## 🙏 Acknowledgement

I sincerely thank **CodeAlpha** for providing the opportunity to build a custom music player and gain practical experience in frontend development.

This project helped me understand how HTML5, CSS3, JavaScript, and the Audio API work together to create interactive media applications.

---

**Author:** Bhuvaneshwari Rebba  
**Internship Organization:** CodeAlpha  
**Project:** Task 4 – Custom Music Player  
**Domain:** Frontend Development

**GitHub Repository:** [CodeAlpha_Music_Player_using_JavaScript](https://github.com/Bhuvaneshwari244/CodeAlpha_Music_Player_using_JavaScript)

**LinkedIn:** [View Project Post](https://www.linkedin.com/posts/bhuvaneshwari-rebba-650800280_codealpha-internship-frontenddevelopment-activity-7410583847085518848-FMVI)

⭐ If you find this project useful, feel free to explore the repository!
