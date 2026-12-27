# First Question

**English** · [Türkçe](README.tr.md)

A short film and an interactive site about how AI got here, from 1950 to today. Both run live in the browser, in English and Turkish.

![The closing scene of the film: "Can machines think?" next to a glass question mark](docs/cover.jpg)
Live:https://firstquestion.vercel.app/


In 1950 Alan Turing asked whether machines can think. I wanted to tell what happened after that question in a way you can watch first and then try with your own hands. So the project has two parts:

1. **The film.** Three and a half minutes, narrated, with an original score. It is not a video file: every scene is drawn in real time with WebGL, and photographs and models break into particles to become the next scene.
2. **The site.** When the film ends, the camera moves straight into a scroll story that covers the same years in more depth, with small demos to play with.

> This is a showcase repository. It presents the project with screenshots and notes; the source code is private.

## The film

| | |
|---|---|
| ![1950, the Bombe](docs/film-1950.jpg) | ![1974, the AI winter](docs/film-1974.jpg) |
| ![1986, backpropagation](docs/film-1986.jpg) | ![1997, Deep Blue v Kasparov](docs/film-1997.jpg) |
| ![2017, the Transformer](docs/film-2017.jpg) | ![2020, AlphaFold](docs/film-2020.jpg) |

It goes from Turing, Dartmouth, the Perceptron and ELIZA, through the AI winters, backpropagation, Deep Blue, AlexNet, AlphaGo, the Transformer and AlphaFold, to language models, RAG, reasoning models and agents.

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` `→` | Back / forward 5 seconds |
| `Esc` | Skip to the site |

You can also jump between scenes from the bar at the bottom, and switch language mid-film.

## What you can try

| Demo | What it does | What is behind it |
|---|---|---|
| **Backpropagation** | Train a network to solve XOR and watch the error fall | A real network with four hidden neurons, trained in your browser |
| **Deep Blue v Kasparov** | Replay game six of 1997 on a 3D board | The actual moves |
| **AlphaGo v Lee Sedol** | Step through game two, up to move 37 | The actual moves |
| **ELIZA** | Chat with a small remake of the 1966 program | About a dozen pattern rules, no AI model |
| **Attention** | Pick a word and see which words it looks at | Weights set by hand to explain the idea |
| **Next word** | Build a sentence and change the temperature | Example scores, real softmax and sampling |
| **RAG** | Ask the same question with and without documents | Word matching over three made-up documents |
| **Agent** | Follow an agent through a plan, a mistake and a fix | A scripted example |

| | |
|---|---|
| ![Training a small network on XOR](docs/site-backprop.jpg) | ![Replaying Deep Blue v Kasparov](docs/site-chess.jpg) |
| ![RAG demo](docs/site-rag.jpg) | ![Agent demo and METR towers](docs/site-agents.jpg) |

## How it works

Plain HTML, CSS and JavaScript, with [three.js](https://threejs.org) r170 for 3D and [Lenis](https://github.com/darkroomengineering/lenis) for smooth scrolling.

- **One particle system links the scenes.** Each scene is a real surface plus a point cloud sampled from it, up to 190,000 points on desktop. During a transition the surface dissolves in a shader while the points travel to the next shape.
- **The film follows the narration.** Each language has its own cue sheet, so the picture stays in step with the voice in both English and Turkish.
- **Quality adapts to the machine.** At startup the page times a few real scenes and picks one of four quality levels. It steps down if playback stutters.
- **Custom post-processing.** Depth of field, bloom, film grain and the glitch effect are written in GLSL.
- **Everything is served locally.** Libraries, fonts, audio and models ship with the project, and a Content Security Policy stops the page from loading anything from elsewhere.
- **It degrades gracefully.** The text and demos work without WebGL, and the page respects `prefers-reduced-motion`.

## Sources and credits

The papers and articles behind the facts are linked at the bottom of the site. Third-party material used in the project, some of it visible in these screenshots, keeps its own licence:

| Material | Credit |
|---|---|
| Bombe, Bletchley Park | [Vintage Fan 5678](https://commons.wikimedia.org/wiki/File:The_Bombe_in_Bletchley_Park_in_2022.jpg), CC BY-SA 4.0 |
| Dartmouth Hall | [Kenneth C. Zirkel](https://commons.wikimedia.org/wiki/File:Dartmouth_Hall_at_Dartmouth_College.jpg), CC BY 4.0 |
| Mark I Perceptron | [Hay and Murray](https://commons.wikimedia.org/wiki/File:Mark_I_Perceptron,_Figure_2_of_operator%27s_manual.png), public domain |
| Teletype ASR-33 | [PantheraLeo1359531](https://commons.wikimedia.org/wiki/File:Teletype_ASR-33_at_Classic_Computing_in_Hof_20250914_(cropped).jpg), CC BY 4.0 |
| Deep Blue | [Anton Chiang](https://commons.wikimedia.org/wiki/File:IBM_Deep_Blue_at_Computer_History_Museum_(9361685537).jpg), CC BY 2.0 |
| GTX 580 chip | Fritzchens Fritz, CC0 |
| Long Room, Trinity College Dublin | [Diliff](https://commons.wikimedia.org/wiki/File:Long_Room_Interior,_Trinity_College_Dublin,_Ireland_-_Diliff.jpg), CC BY-SA 4.0 |
| Chelsea the cat | [Stéfan van der Walt](https://scikit-image.org/docs/stable/api/skimage.data.html), CC0 |
| Chess set, A Beautiful Game | [ASWF](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/ABeautifulGame), CC BY 4.0 |
| Protein, AlphaFold prediction | [Google DeepMind](https://github.com/google-deepmind/alphafold), Apache 2.0 |
| Instruments | VSCO 2 Community Edition, CC0; Salamander Grand Piano by Alexander Holm, CC BY |
| Narration (synthetic) | Kokoro in English; EMA Lightning by Canberk Aslan, Apache 2.0, in Turkish |
| Typeface | Archivo |

Photographs were cropped, colour graded and animated.

## Contact

Made by **Bedirhan Elçik**. [LinkedIn](https://www.linkedin.com/in/bedirhanelcik/) · [bedrhanelck@outlook.com](mailto:bedrhanelck@outlook.com)
