<!-- ✨ Hero ✨ -->
<div align="center">
  <img src="images/welcome.svg" width="100%" alt="Welcome to my GitHub Profile" />
  <br />
  <br />
  <img height="50" src="images/personal_note.svg" alt="My name is Alix and I like Python" />
  <br />
  <br />
  <sub>🗽 coding from New York City &nbsp;·&nbsp; 💼 working at <a href="https://toltiq.com">ToltIQ</a> &nbsp;·&nbsp; 🐍 mostly Python</sub>
  <br />
  <br />
  <img src="images/rainbow_divider.svg" width="100%" alt="" />
</div>

<!-- 🌐 Links -->
<table width="100%" align="center">
<tr>
<td align="center" width="50%">
<a href="https://github.com/aleon-toltiq?tab=repositories">
<strong>Explore my repos</strong>
<br />
<br />
<img height="100" src="images/globe.svg" alt="Spinning globe with a New York pin" />
</a>
</td>
<td align="center" width="50%">
<a href="https://www.youtube.com/watch?v=4t4AQ15yj1M">
<strong>Listen to coding music</strong>
<br />
<br />
<img height="100" src="images/music.svg" alt="Dancing equalizer" />
</a>
</td>
</tr>
</table>

<!-- 📊 Code stats -->
<div align="center">
  <img src="images/rainbow_divider.svg" width="100%" alt="" />
  <br />
  <br />
  <img height="80" src="images/stats_header.svg" alt="My Code Stats" />
  <br />
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aleon-toltiq/aleon-toltiq/output/snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/aleon-toltiq/aleon-toltiq/output/snake-light.svg" alt="A snake eating my contribution graph" />
  </picture>
  <br />
  <br />
  <img src="https://streak-stats.demolab.com?user=aleon-toltiq&background=0D0433&border=32CD32&stroke=32CD32&ring=FF2E88&fire=FF9A00&currStreakNum=FFE600&currStreakLabel=FF2E88&sideNums=00C8FF&sideLabels=32CD32&dates=B45CFF&hide_border=false" alt="GitHub commit streak" />
  <br />
  <br />
  <img src="images/rainbow_divider.svg" width="100%" alt="" />
</div>

<!-- 🕹️ Mini game -->
<div align="center">
  <img height="90" src="images/game_header.svg" alt="The Friday Build: insert coin to play" />
  <br />
  <sub>4 bosses · 4 Python gotchas · one wrong answer and it's game over · no peeking, no running the code</sub>
</div>

> 🦆 **It's 4:59pm on a Friday.** You are the rubber duck on Alix's desk.
> CI is **red**: four tests are failing, and each one is guarded by a Python gotcha.
> Beat all four bosses before 5:01pm. Answer wrong and you start over.

<details>
<summary>🪙 <b>INSERT COIN</b></summary>
<blockquote>

**🦠 BOSS 1: The Haunted Pond**

The first red test. A function that adds a duck to a pond. Simple. Too simple.

```python
def add_duck(name, pond=[]):
    pond.append(name)
    return pond

add_duck("Quackers")
print(add_duck("Bill"))
```

What does it print?

<details>
<summary><b>A)</b> <code>['Bill']</code></summary>
<blockquote>

💀 **GAME OVER: Fresh Pond Fallacy.** When exactly is that <code>[]</code> created? Back to the start!

</blockquote>
</details>

<details>
<summary><b>B)</b> <code>['Quackers', 'Bill']</code></summary>
<blockquote>

✅ **Correct!** Default arguments are created *once*, when the function is defined, so every call shares the same haunted pond.

**🐉 BOSS 2: The Lambda Loop**

Three quack functions, each supposed to remember its own number. They have… opinions.

```python
quacks = [lambda: i for i in range(3)]
print([q() for q in quacks])
```

What does it print?

<details>
<summary><b>A)</b> <code>[0, 1, 2]</code></summary>
<blockquote>

💀 **GAME OVER: Too Trusting.** The lambdas don't look up <code>i</code> when they're made… Back to the start!

</blockquote>
</details>

<details>
<summary><b>B)</b> <code>[3, 3, 3]</code></summary>
<blockquote>

💀 **GAME OVER: Off By One.** So close. Where does <code>range(3)</code> actually stop? Back to the start!

</blockquote>
</details>

<details>
<summary><b>C)</b> <code>[2, 2, 2]</code></summary>
<blockquote>

✅ **Correct!** Closures bind *late*: every lambda reads <code>i</code> when it's called, and by then the loop has left it at 2.

**👾 BOSS 3: The Cloned Pond**

A grid of ponds, one duck dropped in the corner. QA reports ducks *everywhere*.

```python
ponds = [[0] * 3] * 3
ponds[0][0] = "🦆"
print(ponds)
```

What does it print?

<details>
<summary><b>A)</b> <code>[['🦆', 0, 0], ['🦆', 0, 0], ['🦆', 0, 0]]</code></summary>
<blockquote>

✅ **Correct!** <code>* 3</code> copied the *same* inner list three times, so all three rows are one list wearing a trench coat.

**👹 FINAL BOSS: The Banker's Duck**

Last red test. The invoice totals are off by one cent and the accountant duck is *furious*.

```python
print(round(2.5), round(3.5))
```

What does it print?

<details>
<summary><b>A)</b> <code>3 4</code></summary>
<blockquote>

💀 **GAME OVER: Rounded Up, Shut Down.** That's what school taught you. Python went to a different school. Back to the start!

</blockquote>
</details>

<details>
<summary><b>B)</b> <code>2 3</code></summary>
<blockquote>

💀 **GAME OVER: Truncated.** Python isn't chopping the decimals off here. Back to the start!

</blockquote>
</details>

<details>
<summary><b>C)</b> <code>3.0 4.0</code></summary>
<blockquote>

💀 **GAME OVER: Float Away.** <code>round()</code> with one argument hands back an <code>int</code>. Back to the start!

</blockquote>
</details>

<details>
<summary><b>D)</b> <code>2 4</code></summary>
<blockquote>

✅ **Correct!** Python rounds halves to the nearest *even* number (banker's rounding), so 2.5 → 2 and 3.5 → 4.

🏆 **ALL GREEN. YOU BEAT THE FRIDAY BUILD.** ✅✅✅✅

Alix logs off at 5:01pm. The duck is promoted to **Senior Duck** 🦆🎖️

<sub>Speedrun rules: if you got here without a single game over, you may add "Certified Gotcha Hunter" to your LinkedIn. We won't check.</sub>

</blockquote>
</details>

</blockquote>
</details>

<details>
<summary><b>B)</b> <code>[['🦆', 0, 0], [0, 0, 0], [0, 0, 0]]</code></summary>
<blockquote>

💀 **GAME OVER: One Duck, Many Ponds.** Ask yourself how many separate lists that line really made. Back to the start!

</blockquote>
</details>

<details>
<summary><b>C)</b> <code>[['🦆', '🦆', '🦆'], [0, 0, 0], [0, 0, 0]]</code></summary>
<blockquote>

💀 **GAME OVER: Wrong Axis.** The duck didn't swim sideways. Back to the start!

</blockquote>
</details>

<details>
<summary><b>D)</b> <code>TypeError</code></summary>
<blockquote>

💀 **GAME OVER: Panic Quack.** Python is perfectly happy to run this. Too happy. Back to the start!

</blockquote>
</details>

</blockquote>
</details>

<details>
<summary><b>D)</b> <code>NameError</code></summary>
<blockquote>

💀 **GAME OVER: Scope Creep.** The comprehension keeps <code>i</code> alive for its lambdas. Back to the start!

</blockquote>
</details>

</blockquote>
</details>

<details>
<summary><b>C)</b> <code>None</code></summary>
<blockquote>

💀 **GAME OVER: Lost at Sea.** The function definitely returns something. Back to the start!

</blockquote>
</details>

<details>
<summary><b>D)</b> <code>TypeError</code></summary>
<blockquote>

💀 **GAME OVER: False Alarm.** Python runs this without a peep. That's the scary part. Back to the start!

</blockquote>
</details>

</blockquote>
</details>

<div align="center"><img src="images/rainbow_divider.svg" width="100%" alt="" /></div>

<!-- 👋 Footer -->
<div align="center">

<img height="50" width="100%" src="images/marquee.svg" alt="Thanks for stopping by! Come back soon" />
<br />

<img src="https://komarev.com/ghpvc/?username=aleon-toltiq&label=you%20are%20visitor%20%23&color=ff2e88&style=flat-square" alt="Visitor counter" />
<br />
<br />

<img src="images/btn_construction.svg" alt="Under construction" />
<span>&nbsp;&nbsp;</span>
<img src="images/btn_viewed.svg" alt="Best viewed at 800x600" />
<span>&nbsp;&nbsp;</span>
<img src="images/btn_coffee.svg" alt="Powered by coffee" />
<span>&nbsp;&nbsp;</span>
<img src="images/btn_notepad.svg" alt="Made with love in Notepad" />

</div>
