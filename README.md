<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:A7C7E7,50:D8C4F0,100:FFB7C5&height=110&section=header" width="100%" alt="" />

<h1><img src="https://readme-typing-svg.demolab.com?font=Pacifico&size=42&duration=2500&pause=1000&color=B57EDC&center=true&vCenter=true&repeat=false&width=700&height=90&lines=Flappy+Bird+%F0%9F%90%A4" alt="Flappy Bird 🐤" /></h1>

**A tiny bird, a lot of pipes, and "okay, just one more try." ✨**

![C#](https://img.shields.io/badge/C%23-D8C4F0?style=for-the-badge)
![.NET](https://img.shields.io/badge/.NET-8.0-A7C7E7?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows_Forms-B5EAD7?style=for-the-badge)
![DevExpress](https://img.shields.io/badge/DevExpress-24.2-FFDAC1?style=for-the-badge)

<br/>

<img src="CSharpFlappyBird/Resources/yellowbird-upflap.png" width="60" alt="Yellow bird, wings up" />
&nbsp;&nbsp;
<img src="CSharpFlappyBird/Resources/yellowbird-midflap.png" width="60" alt="Yellow bird, wings level" />
&nbsp;&nbsp;
<img src="CSharpFlappyBird/Resources/yellowbird-downflap.png" width="60" alt="Yellow bird, wings down" />

</div>

My take on the classic Flappy Bird, built with C# and Windows Forms. There's no game engine here: the movement, animation and collisions all run on timers and a bit of patience.

> 🇹🇷 C# .NET 8, Windows Forms ve DevExpress ile, oyun motoru kullanmadan yazılmış bir Flappy Bird oyunu.

## What's inside 🌷

- 🐤 A bird that flaps with sprite animation
- 🌿 Pipes that appear at random heights
- 💥 Collision checks for the pipes and the ground
- 🔢 A live score drawn with the classic number sprites
- 🏆 A score table where you can add your name and score

## Controls 🎮

| Key | What happens |
| :-: | :-- |
| **Any key** | Starts the round |
| **Hold Space** | The bird hops up and hovers |
| **Release Space** | Gravity takes over |
| **Any key after game over** | Takes you back to the start screen |

## Try it yourself 🚀

You'll need Windows, Visual Studio 2022 with the **.NET desktop development** workload, and **DevExpress WinForms 24.2** (licensed or trial).

```bash
git clone https://github.com/dildasoftware/FlappyBirdDilarawfde.git
```

Open `CSharpFlappyBird.sln`, press **F5** and click **Oyuna Başla** (Start game). Good luck! 🍀

## Inside the repo 📁

```text
CSharpFlappyBird/
├── Objects/          # Bird, pipes, scoreboard, start and game over screens
├── Scripts/          # Sprite animation
├── Resources/        # Images
├── frmAnaEkran.cs    # Main menu and score table
└── frmPlay.cs        # The game itself
```

## Good to know 🌱

Scores are typed in by hand and disappear when the app closes. Saving them automatically would be a lovely next step.

This is a non-commercial learning project inspired by the original *Flappy Bird* by Dong Nguyen.

---

<div align="center">

Made with 💜 and ☕ by [**Dilara**](https://github.com/dildasoftware)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFB7C5,50:D8C4F0,100:A7C7E7&height=90&section=footer" width="100%" alt="" />

</div>
