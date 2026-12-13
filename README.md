
<div align="center">
  <img src="src/banner_corner.gif">
</div>

```python
# You can use this code in your IDE.
class ReversalReside:
    def __init__(self):
        self.name = "Егор Мостренов"
        self.nick = "ReversalReside"
        self.age = 17
        self.birthplace = "с.Смоленск, Алтайский край"
        self.stacks = ["Python", "JS", "Java", "Rust", "C++"]
        self.traits = {"выгорание": "быстрое", "софтскилы": "коммуникабельный", "мотивация": "ленивый"}
        self.links = {"portfolio": "https://reversalresideditigal.vercel.app", "tg": "@Vu4erk"}
        
    def code(self, task):
        if self.traits["мотивация"] == "ленивый":
            print(f"{self.nick}: *звуки выгорания на {self.stacks[0]}*")
            return "Потом допишу (никогда)"
        return f"Фигачим {task} на {', '.join(self.stacks[:3])}"

dev = ReversalReside()
print(f"{dev.name}, {dev.age} лет, родился в {dev.birthplace}")
print(f"ТГ: {dev.links['tg']} | Портфолио: {dev.links['portfolio']}")
print(dev.code("бот")) 
```
---
<div align="center">
  <a href="https://devtrack.live/u/reversalreside?utm_source=github&utm_medium=readme&utm_campaign=hall-of-fame">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://devtrack.live/api/badge/hall-of-fame?user=ReversalReside">
      <img alt="DevTrack Hall of Fame" src="https://devtrack.live/api/badge/hall-of-fame?user=ReversalReside&theme=daylight">
    </picture>
  </a>
</div>
<p align="center">
  <a href="https://devtrack.live/u/reversalreside?utm_source=github&utm_medium=readme&utm_campaign=streak-badge">
    <img src="https://devtrack.live/api/badge/streak-shield?user=ReversalReside" alt="DevTrack Streak">
  </a>
  &nbsp;
  <a href="https://devtrack.live/u/reversalreside?utm_source=github&utm_medium=readme&utm_campaign=commits-badge">
    <img src="https://devtrack.live/api/badge/commits?user=ReversalReside" alt="DevTrack Commits">
  </a>
</p>
