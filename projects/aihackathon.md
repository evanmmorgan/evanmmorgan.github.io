---
layout: project
type: project
image: img/aihackathon/turtle-square.svg
title: "Google AI Hackathon"
date: 2025
published: true
labels:
  - AI
  - Unity
  - C#
  - Google Cloud
summary: "My team developed an AI chatbot that teaches people about Hawaiian green sea turtles and won first place in the Unity section."
---

<img class="img-fluid rounded" src="../img/aihackathon/turtle-banner.svg" alt="Illustration of a Hawaiian green sea turtle underwater, saying: Aloha! Ask me about sea turtles.">

*An illustration of the idea: a sea turtle that answers your questions.*

In April 2025, my team entered the Google AI Hackathon at UH Mānoa. We built an interactive turtle in Unity that answers questions about Hawaiian green sea turtles. You type a question, the turtle replies, and the answer comes from Google's Gemini 1.5 model. We won first place in the Unity section.

Unity does not talk to Gemini directly. It sends the text to a small web server that we ran on a Linux virtual machine in Google Compute Engine, and that server calls Gemini and returns the reply. Much of the work was in the connections between those pieces: permission errors from Google Cloud, an insecure connection that Unity refused to open, and a tunnel that we replaced with a fixed address on the virtual machine.

<img class="img-fluid" src="../img/aihackathon/turtle-chatbot.svg" alt="Diagram of the chatbot: a Unity app sends the conversation to a web server on Google Compute Engine, which asks Gemini for a reply">

*How a question travels from the turtle in Unity to Google's Gemini model and back.*

My main contribution to the code was the chatbot's memory. In our first version, the turtle forgot each question as soon as it answered. A language model keeps nothing between requests, so I changed our C# scripts to store the conversation and send the full history with every new question. After that, you could ask a follow-up and get an answer that made sense.

The project taught me to get the whole path working before improving any part of it. A clever prompt is worth nothing while the server returns a 403 error. I also learned how client and server requests work by fixing broken ones, which helped when I built the backend of [Class Detective](class-detective.html) a year and a half later.

The code is in the [AlohaData Team 8 repository](https://github.com/evanmorg/AlohaData-Team8) on GitHub.
