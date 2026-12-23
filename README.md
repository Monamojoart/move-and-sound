# EAST 471 – Movement and Sound

An interactive card game for dancers. Draw a card, get a movement idea, and play the sound with your body through a camera.

By Elisabete Almeida (Mona Mojo), Electroacoustic Studies, Concordia University, Montréal. EAST 471, Independent Study, supervised by Norah Lorway. December 2026.

## Who it is for

Dancers and emerging artists who have no studio, no team and no instrument. It is also designed with low mobility and visual impairment in mind.

## How to run the web version

1. Download `index.html` from this page and open it in Chrome or Edge.
2. Press **Draw a card**, or the space bar.
3. Choose a sound mode: Bed, Instrument or Score.
4. Press **Play with movement (webcam)** and dance. You can also use touch, the keyboard or a MIDI keyboard.
5. Set the timer, and keep notes in the session log.

The camera image stays on your device.

## How to run the Max/MSP patch

All the patch files are in an open folder here: [move-and-sound-max-patch](https://github.com/Monamojoart/move-and-sound-max-patch). That page is private and shared with my teacher, because the card system comes from a patron-only post by Federico Foderaro.

1. Download the whole folder, keep the files together, and connect to the internet. The body tracking loads from the web.
2. Open `365presentation_.maxpat` in Max 9 and allow the camera.
3. Click the speaker icon to turn the sound on.
4. Press the space bar to turn the card system on or off, then click **draw a card**.
5. Stand back so the camera sees your whole body. Reach with your left or right hand to turn a sound on or off.

Recordings by other artists are not in the shared folder, so a few cards play no sound.

## Versions

- **Max/MSP patch:** movement cards, body tracking and sounds. Adapted from existing patches, credited below.
- **Web version:** this page. Directed by Elisabete Almeida, with code written by Claude AI.
- **Dance Cards:** my own concept, where dance and movement make the music. Based on my earlier patches and prototypes, and built with Claude AI. It works in a browser and in Max. Files: [`dance-cards` folder](https://github.com/Monamojoart/move-and-sound-max-patch/tree/main/dance-cards) (private, for assessment).
- **Unity version:** easier to share, more visual and more interactive. Directed by Elisabete Almeida, with visuals and interaction by Antoine McNabb. Files: [`unity` folder](https://github.com/Monamojoart/move-and-sound-max-patch/tree/main/unity) (private, for assessment).

## Development process

1. **Winter 2026, first patch.** I made the first Max/MSP version for EAST 365 (Project #3, March 2026) and studied how pose tracking, cards and triggers talk to each other.
2. **Finding the gestures.** I did a simple hand wave, wrote down the numbers I saw in the objects, and used them to set the trigger for each sound.
3. **Trial and error.** The pirouette was impossible to track. Clear, precise gestures worked best.
4. **Fall 2026, web version.** I directed a browser version built with Claude AI, then added a session log and a mode that describes your movement aloud.
5. **Fall 2026, Dance Cards.** I took what I learned from the earlier patches and prototypes and made a new version with Claude AI, where the dancer's movement plays the chords.
6. **Fall 2026, Unity version.** I wanted the game to be easy to share, more visually appealing and more interactive. Antoine McNabb and I met about every two weeks and stayed in direct contact. I directed the game and gave him my material. He built the visuals and interaction, and taught me Unity along the way.

**New since EAST 365:** the web version, Dance Cards, the Unity version and the accessibility features. The Max/MSP patch is the starting point, and it was already submitted for that course.

## What I did

I am the producer, composer and director of this project.

- **Idea:** the video game was my idea: a card game that gives dancers a movement idea and lets the body play the sound
- **Cards:** I wrote all the movement cards, for every version
- **Music:** I composed the ambient pieces and played the piano recordings
- **Sound and gesture:** I tested movements, read the tracking numbers, and connected sounds to the cards and hands
- **Direction:** I directed how the game should look and feel, and gave Antoine the material that the Unity version is based on
- **Learning:** I am new to code and did not know Unity before. I met with Antoine about every two weeks to learn how to use my basic coding skills in it. I also learned how the Max patch works and how to build with Claude AI

## Help I received

I was helped throughout this project, and I did not build it alone.

- **Antoine McNabb** teaches in a video game course at a college in Montréal. He encouraged me to use Unity and taught me how it works. He made the visuals and the interactive part of the Unity version, based on the material I gave him, and explained the project in voice notes
- **Norah Lorway** supervised this independent study
- **Teresa Connors**, my teacher, made the camera trigger code
- **Federico Foderaro** made the card system that I adapted
- **lysdexic-audio, Rob Ramirez and Lintang Wisesa** made the body tracking examples behind the patch
- **Claude AI** wrote the code for the web version, helped me build Dance Cards, and helped me draft this documentation

## My take on this project

For me, the body is part of the musical instrument. I wanted a composition that can grow from a simple hand swipe.

The cards bring surprise. They give the dancer an artistic direction, but nobody knows what comes next. I like that balance between control and chance.

Working with the camera also changed how I move. My big acrobatic movements were hard for it to read, so I had to become smaller and more precise in some moments. The technology became a partner in the choreography.

I also want more people to be able to create, including dancers with no studio, people with low mobility and people with a visual impairment.

**Inspirations:** Brian Eno and Peter Schmidt's *Oblique Strategies*, James Thierrée's *La Symphonie du Hanneton*, and Stephen Wangh's *An Acrobat of the Heart*, inspired by the work of Jerzy Grotowski.

**Next:** more cards, more responsive sound, and tracking more than one dancer.

## Credits

| Who | What they contributed |
| --- | --- |
| Elisabete Almeida (Mona Mojo) | Video game idea, Dance Cards concept, production, direction, composition, piano, all the movement cards |
| Antoine McNabb | Visuals and interaction for the Unity version, and Unity teaching |
| Federico Foderaro | Card system in Max, from his patron-only post [Getting Unstuck with Oblique Strategies Cards](https://www.patreon.com/posts/getting-unstuck-150583650) |
| Teresa Connors | Camera trigger code in Max |
| lysdexic-audio | [jweb-pose-landmarker](https://github.com/lysdexic-audio/jweb-pose-landmarker), body tracking patch for Max |
| Rob Ramirez | [jweb-mediapipe](https://github.com/robtherich/jweb-mediapipe), the example that inspired the body tracking patch |
| Lintang Wisesa | [MediaPipe in JavaScript](https://github.com/LintangWisesa/MediaPipe-in-JavaScript), credited inside the body tracking patch |
| Google | MediaPipe body tracking technology |
| Brian Eno and Peter Schmidt | Oblique Strategies (1975), the card deck that inspired the idea |
| Claude AI (Anthropic) | Code for the web version and Dance Cards, and help drafting this text |

### Music and sounds in the Max/MSP patch

- **My course compositions:** EAST365_01ambientsong and EAST365_AMBIENT3. I also played the piano on piano_L1 and piano_l3.
- **Album recording with my collaborators:** "song#1 album", with Holland and Caleb (not in the shared folder)
- **Recordings by other artists, not my work and not in the shared folder:** "Interplay" and "Empathy" (Bill Evans), "That's How I Feel" (Jiro Inagaki & Soul Media), "Youbati" (Boulila)
- **Other sounds:** gion and kitsune from the Aeoner sounds by [airhaert](https://linktr.ee/airhaert), and cello-f2, which comes with Max
