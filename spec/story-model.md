# Story Model: Argument, World, Beats, Words, Evidence

This is the part that decides whether the site's any good. Spend your time here. It's also the cheapest part to change.

---

## 1. The Argument

One sentence a stranger could disagree with.

- Good: "You can build the small software you're renting."
- Not yet: "Software is changing." Nobody can argue with that, so nobody cares.
- Not yet: "Our platform helps teams move faster." That's an ad.

Write who it's for and what they believe before they arrive. The gap between that and your sentence is the story.

## 2. The World

One place, where the argument can be watched happening. Test it with three questions:

1. **Can one thing in it grow or shrink?** That's your scroll.
2. **Is there a before and an after you'd recognise in a photo?** Those are your first and last frames.
3. **Does it make sense without a label?** If you have to explain the metaphor, pick another one.

Examples, so you can see the shape. Don't use these, use yours:

| Argument | World | What changes |
|---|---|---|
| Own small software instead of renting it (the reference site) | A night street under a glass tower | One lit house becomes a city, the tower goes dark |
| Fixing things beats replacing them | A landfill beside a workshop | The pile shrinks, the bench lights stay on |
| Sleep isn't lost time | A city seen from a bedroom window | Lights go out one by one and the sky gets clearer |

## 3. The Colour Rule

Write it as a sentence: *"Blue is rented, red is owned."* Two colours, three at the most. Everything else is black, white or grey. The rule covers the scene, the charts, the buttons and the share images.

Check the pair with a colour-blindness simulator, and never let colour be the only difference. The reference site's rented things are also tall and its owned things are also small.

## 4. The Beat Sheet

`story/beats.json`, validated by `spec/contracts/beats.schema.json`. 5 to 12 beats. Each one has:

- **`change`**: what's different in the world after this beat. If you can't fill this in, it isn't a beat.
- **`shot`**: what the reader sees, in one line.
- **`says`**: the point, in one line. Not the finished copy.
- **`evidence`**: ids from the evidence list, or none.
- **`feel`**: one word for the music and the sound to work from.

A shape that works, and you don't have to use it:

1. The argument, straight away. First line, first screen.
2. How it is now. The reader should recognise themselves.
3. What it costs. Your strongest number.
4. The other way.
5. Who went first.
6. Who's going now.
7. Who's next. This one's a bet and says so.
8. When this *doesn't* apply. Don't skip it.
9. One thing to do today.

## 5. The Words

- Write it to be said out loud. Read it aloud before you record anything. If you run out of breath, it's two sentences.
- 20 to 60 words a beat. 800 to 1,100 for the whole narrated part, which is about 6 to 8 minutes spoken.
- Say it once. The scene's already repeating it for you.
- Headlines carry the argument on their own. Someone who only reads those should still get it.
- Put the problem on the second screen. On build.wynter.ai it took 11 screens to turn up, and moving it was the biggest single fix.
- If you name three problems, answer each one once, in the same order.
- Tell each fact in one place. Merging the repeats took that site from 58 screens to 34 and nothing got lost.
- Match the order of the page to the order of the story. A screen reader, a search engine and your narrator all read the same document.

## 6. The Evidence

Every entry in the evidence list has the claim, the number, the source's name, the exact page, the date you opened it, and the **caveat**: who paid for it, how many people they asked, what it doesn't prove.

- Open the page and find the number yourself. An AI summary isn't a source.
- Prefer the original over an article about it.
- If the company sells something, say so in the caveat. If numbers from two years aren't measured the same way, don't put them on the same axis.
- If you can't find a source, cut it or say it's your opinion. Both are fine. Fudging isn't.
- 3 to 6 solid numbers is plenty.
