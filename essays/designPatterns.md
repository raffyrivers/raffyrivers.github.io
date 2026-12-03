---
layout: essay
type: essay
title: "Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-02
published: true
---
<p align="center">
    <img  width="250px" class="rounded float-start pe-4" src="../img/design.jpg">
</p>

## Introduction
If I were to be asked this question before writing this essay, I would have stated design patterns to be common procedures one would perform
when implamenting something. It is easy to recognise why a software engineer would make use of design patterns as it allows 
them to implament new software using pre-existing software. The first thing that comes to mind when hearing the phrase, in 
relation to software development, are coding standards. Coding standards are a product of design patterns but, how do they relate? What really are design pattern? 
How are they useful? Answering these questions will help define what exacty design patterns are in relation to software design and how I implament them.

## Definition
In software, Design patterns is said to be "a reusable solution to a commonly needed behavior in software". ([1](https://en.wikipedia.org/wiki/Software_design_pattern)) Design patterns act like the foundation/template
for a particular problem which can be modified to better fit that problem. This is especially usful in software as it allows simple solutions
to many problems that may occur. As mentioned before, coding standards are a product of design patterns. Coding standards allow other programmers (and even yourself) to better understand your software. 

## Implementing Design Patterns
Learning of what exactly a design pattern is reminded me of the template used in my team and I's final project ([Manoa-Forums](https://github.com/manoa-ics-forum/manoa-forums.git)). Templates are a very usful and practical
form of design patterns. A template has been used to create the website you are reading this essay from. The template used to build my team and I's final project was the [nextjs-application-template](https://ics-software-engineering.github.io/nextjs-application-template/). This template has
been used for several of the assignments in the ICS 314 course I am currently taken and saved me a lot of time and effort. An additional example of design patterns can be seen in game engines. 
In pygame, to run a game users must first create a window and initialize graphics. Users must define a windows dimensions and any events pygame should listen for. A particular event could be closing the window. The user must tell pygame how to handle such an event. Another game engine, raylib, uses very similar code to create a window and initialize graphics. These are both examples for coding standards.

The following code snippets show the process of creating a window in both game engines.
Notice how similar the two are despite the different programming langauge.

### Pygame Window Creation (Python)
```
# Example file showing a basic pygame "game loop"
import pygame

# pygame setup
pygame.init()
screen = pygame.display.set_mode((1280, 720))
clock = pygame.time.Clock()
running = True

while running:
    # poll for events
    # pygame.QUIT event means the user clicked X to close your window
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # fill the screen with a color to wipe away anything from last frame
    screen.fill("purple")

    # RENDER YOUR GAME HERE

    # flip() the display to put your work on screen
    pygame.display.flip()

    clock.tick(60)  # limits FPS to 60

pygame.quit()
```

### Raylib Window Creation (C)
```
#include "raylib.h"

//------------------------------------------------------------------------------------
// Program mainhttps://en.wikipedia.org/wiki/Software_design_pattern entry point
//------------------------------------------------------------------------------------
int main(void)
{
    // Initialization
    //--------------------------------------------------------------------------------------
    const int screenWidth = 800;
    const int screenHeight = 450;

    InitWindow(screenWidth, screenHeight, "raylib [core] example - basic window");

    SetTargetFPS(60);               // Set our game to run at 60 frames-per-second
    //--------------------------------------------------------------------------------------

    // Main game loop
    while (!WindowShouldClose())    // Detect window close button or ESC key
    {
        // Update
        //----------------------------------------------------------------------------------
        // TODO: Update your variables here
        //----------------------------------------------------------------------------------

        // Draw
        //----------------------------------------------------------------------------------
        BeginDrawing();

            ClearBackground(RAYWHITE);

            DrawText("Congrats! You created your first window!", 190, 200, 20, LIGHTGRAY);

        EndDrawing();
        //----------------------------------------------------------------------------------
    }

    // De-Initialization
    //--------------------------------------------------------------------------------------
    CloseWindow();        // Close window and OpenGL context
    //--------------------------------------------------------------------------------------

    return 0;
}
```

## Conclusion
Design patterns have many practical applications in many fields. There are countless other examples of design patterns in software engineering
these are only some that I am familar with. Design patterns are what software is built off of.

### Sources

1 [https://en.wikipedia.org/wiki/Software_design_pattern](https://en.wikipedia.org/wiki/Software_design_pattern)

