<p>
<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="film/poster-phone.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="film/poster.webp">
  <source media="(max-width: 600px)" type="image/avif" srcset="film/film-phone.avif">
  <source type="image/avif" srcset="film/film-wide.avif">
  <source media="(max-width: 600px)" srcset="film/film-phone.webp">
  <img src="film/film-wide.webp" width="100%" alt="A night flight through a slow PC. The question Why is it so slow hangs over a valley of blue blocks. A trail of hot orange blocks leads past rows of closed programs with X eyes, to the one orange program still holding them, and into a burning flame.">
</picture>
</p>

# Follow the heat

Every block up there is something running on a slow PC. The orange ones are why you're waiting. The ones with X eyes already closed, but something won't let them go.

I hunt those down, on PCs, in apps and in code, and turn what I learn into open source tools. Each one started with a real problem on my own computer.

I'm a vibe coder who likes proof. I build with AI, test everything hard, and nothing goes out until it holds up.

## Pick your problem

<p>
<a href="https://github.com/Bigmexican1994/lag-heatmap"><img src="film/sign-lag-heatmap.webp" width="50%" alt="lag-heatmap, finds the slow part"></a><a href="https://github.com/Bigmexican1994/zombie-alarm"><img src="film/sign-zombie-alarm.webp" width="50%" alt="zombie-alarm, finds what's holding them"></a>
</p>

**Something is slow right now.** [lag-heatmap](https://github.com/Bigmexican1994/lag-heatmap) measures what is slowing down your PC, your apps or your code, then checks that the fix really worked. It's a skill for Claude Code.

**It gets slower the longer it stays on.** [zombie-alarm](https://github.com/Bigmexican1994/zombie-alarm) names the program behind it, or ranks the likely drivers. It's one Python file for Windows.

## I tried to fool it

I planted bugs on purpose, shuffled them, and asked zombie-alarm what was wrong. 384 times. It got **383 right**. The one it missed, it said it couldn't tell. It never blamed an innocent program. [Here's the proof](https://github.com/Bigmexican1994/zombie-alarm/blob/main/PROOF.md).

Got a wrong result? Tell me on [lag-heatmap](https://github.com/Bigmexican1994/lag-heatmap/issues) or [zombie-alarm](https://github.com/Bigmexican1994/zombie-alarm/issues). Corrections are welcome.
