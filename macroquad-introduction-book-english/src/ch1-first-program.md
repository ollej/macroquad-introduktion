# Your first Macroquad app

<div class="noprint">

![Screenshot](images/screenshots-web/first-program.png#center)

</div>
<div class="onlyprint">

![Screenshot](images/screenshots-print/first-program.png#center)

</div>

Now it's time to develop your first application with Macroquad. Start by
[installing](https://www.rust-lang.org/learn/get-started) the programming
language Rust if you don't already have it.

## Implementation

Create a new Rust project using the Cargo command line tool and add
`macroquad` with version `0.4` as a dependency. If you want, you can give your
game a more interesting name than "my-game".

```sh
cargo new --bin my-game
cd my-game/
cargo add macroquad@0.4
```

Your `Cargo.toml` file should now look like this:

```toml
[package]
name = "my-game"
version = "0.1.0"
edition = "2024"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
macroquad = "0.4"
```

Open the file `src/main.rs` in your favorite text editor and change the
content to look like this:

```rust
{{#include ../../my-game/examples/first-program.rs}}
```

Run your application with `cargo run`, and a new window with a dark purple
background will open once the compilation has finished.

## Description of the application

The first line is used to import everything you need from Macroquad. This is
most easily done by importing `macroquad::prelude::*`, but it is also possible to
import only the features that are used.

The attribute `#[macroquad::main("My game")]` is used to tell Macroquad which
function will be run when the application starts. When the application is
started, a window will open with the argument as the title, and the
function will be executed asynchronously. If you have named your game
something more interesting you should change the text `My game´ to the name of
your game.

```admonish info title="Control the window configuration"
To change the configuration for the window, such as the size or whether it
should start in fullscreen mode, you can use the struct
[Conf](https://docs.rs/macroquad/latest/macroquad/window/struct.Conf.html)
instead of the string as an argument.
```

Inside the `main` function there is a loop that never ends. All the game logic
will be placed inside this game loop and will be executed in every frame. In our
case we clear the background of the window with a dark purple color with the
function `clear_background(DARKPURPLE)`. At the end of the loop is the
function `next_frame().await` which will wait until the next frame is
available.

```admonish note title="Clears with black as default"
Even if `clear_background()` isn't used explicitly, the screen will be cleared
with a black color at the start of each frame.
```

```admonish tip title="Challenge: Change background color" class="challenge"
Try changing the background of the window to your favorite color.
```

<div class="noprint">

## Quiz

Try your new knowledge by answering this quiz before you continue to the next
chapter.

{{#quiz ../quizzes/first-program.toml}}

</div>

<div class="page-break"></div>

## Publish on the web (if you want)

One of the big advantages with Rust and Macroquad is that it is very easy to
compile a standalone application for different platforms. How this works will
be explained in a [later chapter](release-game.md) of this guide. If you want,
you can setup a GitHub deploy action to publish a web version of the game
every time you commit.

When you created the game with `cargo new` a local Git repository was also
created. Start by committing your changes locally. After that you can create a
repository on GitHub and push the code there.

```admonish note title="The name of the game"
The two files below refer to `my-game.wasm`. If you've changed the name of
your crate to something other than `my-game` you need to change those
references.
```

You need an HTML file to show the game. Create a file called `index.html` in
the root of the project/crate and add the following content:

```html
{{#include game.html}}
```

For the game to work in the browser, we also need a JavaScript file called
`mq_js_bundle.js`. This file is provided by Macroquad and acts as a bridge
between the WebAssembly (WASM) binary and the browser, allowing the game
to interact with browser APIs for things like graphics, audio and input.

Download the file by running the following command from the root of your
project:

```sh
curl -LO https://not-fl3.github.io/miniquad-samples/mq_js_bundle.js
```

You should now have both `index.html` and `mq_js_bundle.js` in the root of
your project. Remember to add both files to your Git repository.

The following GitHub Actions Workflow will compile the game to WASM and put
all files in place so that the game will work on the web. Place the code in
`.github/workflows/deploy.yml`.

```yaml
{{#include ../../my-game/examples/deploy-early.yml}}
```

Commit and push! You can follow the build under the **Actions** page of the
repository. The first time you push your code the game will be built and all
files placed in the correct place, in the root of the branch `gh-pages`, but
no web page will be created. You need to change a configuration of the GitHub
repository under **Settings** > **Pages** > **Build and deployment**. Set
`gh-pages` as the branch from which to deploy the web page.

![Github Pages Settings](images/github-pages-settings.png)

When the build is done you will be able to play your game on
`https://<your-github-account>.github.io/<repository-name>`.

It won't be much of game yet, only a purple background. But you have delivered
early, and the project is configured for continuous delivery. Every time you
add functionality to the game and push the code to GitHub, you will be able to
play the latest version of the game on the web. In the next chapter things
will start to move!
