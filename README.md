# Emoji Mixer

[![CI](https://github.com/MattFor/emoji-mixer/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/emoji-mixer/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/emoji-mixer)](https://www.npmjs.com/package/emoji-mixer)
[![PyPI](https://img.shields.io/pypi/v/emoji-mixer)](https://pypi.org/project/emoji-mixer/)
[![crates.io](https://img.shields.io/crates/v/emoji-mixer)](https://crates.io/crates/emoji-mixer)
[![Go Reference](https://pkg.go.dev/badge/github.com/MattFor/emoji-mixer/v2.svg)](https://pkg.go.dev/github.com/MattFor/emoji-mixer/v2)
[![JSR](https://jsr.io/badges/@mattfor/emoji-mixer)](https://jsr.io/@mattfor/emoji-mixer)
[![Packagist](https://img.shields.io/packagist/v/mattfor/emoji-mixer)](https://packagist.org/packages/mattfor/emoji-mixer)
[![Gem](https://img.shields.io/gem/v/emoji_mixer)](https://rubygems.org/gems/emoji_mixer)
[![NuGet](https://img.shields.io/nuget/v/EmojiMixer)](https://www.nuget.org/packages/EmojiMixer)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![|](https://img.shields.io/badge/-6e7681?style=flat)
[![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/T2yNra8A9x)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)

Get the URL of a Google Emoji Kitchen image for two emojis.

**[emojimixer.mattfor.com](https://emojimixer.mattfor.com/)** shows every mix in one table, with its URL and its line of code.

![Two emojis fly at each other and become one Emoji Kitchen mix, eight times: a laughing fire, an octopus with sunglasses, a crying slice of bread. Each mix shows the call that finds it in another language](https://raw.githubusercontent.com/MattFor/emoji-mixer/master/docs/images/showcase.gif)

## Features

- 147,000 pairs of 619 emojis, each with the newest image that Google has for it.
- One small library for eight ecosystems, with the same data and the same functions.
- No network call and no API key: the whole table is in the package, and the answer is a plain image URL.
- Characters and codepoints both work: `"☕"` or `"2615"`, with or without the FE0F variation selector.
- An unknown pair gives an empty result, or an error that says why.

## Install

```sh
npm install emoji-mixer   # JavaScript / TypeScript, Node.js 20.19+
pip install emoji-mixer   # Python 3.10+
cargo add emoji-mixer     # Rust
go get github.com/MattFor/emoji-mixer/v2   # Go 1.21+
deno add jsr:@mattfor/emoji-mixer   # Deno, or npx jsr add @mattfor/emoji-mixer
composer require mattfor/emoji-mixer   # PHP 8.2+
gem install emoji_mixer   # Ruby 3.3+
dotnet add package EmojiMixer   # .NET 10+
```

## Usage

```js
import getEmojiMixUrl, { checkSupported } from 'emoji-mixer';

getEmojiMixUrl('🔥', '😃'); // https://www.gstatic.com/android/keyboard/emojikitchen/20201001/u1f603/u1f603_u1f525.png
getEmojiMixUrl('🔥', 'x'); // undefined
checkSupported('🔥'); // every pair with 🔥
```

```sh
curl -so mix.png "$(python -c 'import emoji_mixer; print(emoji_mixer.get_emoji_mix_url("🐙", "😎"))')"
```

The [API reference](https://github.com/MattFor/emoji-mixer/blob/master/docs/api.md) has the call in each language, every function and the data format.

![Thirty mixes, such as a sleepy cup of coffee, a rich pig, a lion with a crown and a robot with doughnut eyes](https://raw.githubusercontent.com/MattFor/emoji-mixer/master/docs/images/mixes.webp)

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).

### Attributions

- Created by MattFor | Discord tag: mattfor | [Github](https://github.com/MattFor)
- Inspired by [emoji-kitchen](https://github.com/xsalazar/emoji-kitchen) [made by Xavier Salazar a.k.a [xsalazar](https://github.com/xsalazar)]
