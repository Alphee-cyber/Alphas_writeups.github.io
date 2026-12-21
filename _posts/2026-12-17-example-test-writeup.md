---
layout: post
title: "Tab Tab Attack Challenge Picoctf"
date: 2026-12-21
categories: picoctf web
---
## Challenge
Hi everyone this is my first writeup ever so please give me some slack!
The problem is rated easy and was created by syreal. Here are the instructions: Using tabcomplete in the Terminal will add years to your life, esp. when dealing with long rambling directory structures and filenames." Then there's a link to Addadshashanammu.zip.

## Approach
So first things first I used `$wget Addadshashanammu.zip` (fyi starting out I thought the dollar sign meant you entered that too but it just means the start of the user input for the shell.) Using wget, I was able to download the zip file. Now this is where I got a bit unconventional since I didn't really know what I was doing. Instead of unzipping the file, I ran `cat Addadshashanammu.zip` and got this huge complicated output which I believe looked the way it did because I didn't unzip the file:


## Solution
Yessir rizzler
