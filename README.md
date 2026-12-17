# Database Study Guide

[View live site](https://keoramets.github.io/StudyGuide/) · [Portfolio](https://keoramets.github.io/julius-portfolio-website/)

An interactive review tool with 103 study items across three database chapters. Students can practice recall with flashcards or take a multiple-choice quiz.

[![Database Study Guide homepage](https://raw.githubusercontent.com/keoramets/julius-portfolio-website/bf85e342d9e8867324977ae8ba4236f391b25b3c/docs/previews/StudyGuide.jpg)](https://keoramets.github.io/StudyGuide/)

## Try it

Select a chapter and rate your confidence on a few flashcards. Switch to multiple choice to try shuffled options and review the simulated exam score.

## Implementation

The chapter data and JavaScript quiz engine are in [index.html](index.html). Separate functions build questions, track responses and summarize the session. The app runs entirely in the browser.

## Run locally

From the repository root, run `python -m http.server 8000` with Python 3 and open [localhost:8000](http://localhost:8000/).
