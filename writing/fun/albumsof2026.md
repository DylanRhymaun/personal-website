---
layout: default
title: "Albums of 2026"
custom_css: albumsof2025.css
---

<style>
.album {
    container-type: inline-size;
    width: max(100%, 50vw);          /* overflow the wrapper up to 50% of screen */
    position: relative;
    left: 50%;
    transform: translateX(-50%);
    text-align: left;                /* overrides the wrapper's justify */
    --ink: #24402f;
    --muted: #5b5f5c;
    --line: #dcdad4;
    --pill: #e9ede6;
    --serif: Georgia, "Times New Roman", serif;
  }
 
  .card {
    display: grid;
    grid-template-columns: 41fr 59fr;
    background: #fbfaf7;
    color: var(--ink);
    line-height: 1.2;
  }
 
  /* Square cover, grows if the text side gets taller */
  .cover {
    display: block;
    width: 100%;
    height: 100%;
    min-height: 41cqw;
    object-fit: cover;
    background: #d6d7cd;
    margin: 0; 
  }
 
  .info {
    padding: 3cqw;
    display: flex;
    flex-direction: column;
    gap: 1.9cqw;
    min-width: 0;
  }
 
  /* Header: band + title left, rank right */
  .head {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .band {
    margin: 0 0 0.4cqw;
    font-size: 1.5cqw;
    font-weight: 700;
    letter-spacing: 0.14em;
    text-transform: uppercase;
  }
  .title {
    margin: 0;
    font: 3.6cqw/1.1 var(--serif);
    width: auto; 
    text-align: left; 
  }
  .rank {
    margin: 0;
    padding-left: 1.8cqw;
    border-left: 1px solid var(--line);
    font: 4.6cqw/1 var(--serif);
  }
  .rank span { font-size: 1.7cqw; margin-right: 0.2cqw; }
 
  /* Pills */
  .pills {
    display: flex;
    flex-wrap: wrap;
    gap: 0.8cqw;
    margin: 0;
    padding: 0 0 1.9cqw;
    list-style: none;
    border-bottom: 1px solid var(--line);
  }
  .pills li {
    padding: 0.6cqw 1.1cqw;
    background: var(--pill);
    border-radius: 999px;
    font-size: 1.35cqw;
    font-weight: 600;
    color: #455c4e;
  }
 
  /* Lyric and review */
  .lyric {
    margin: 0;
    padding-bottom: 1.9cqw;
    border-bottom: 1px solid var(--line);
    font: italic 2.1cqw/1.2 var(--serif);
  }
  .review {
    margin: 0;
    font-size: 1.5cqw;
    line-height: 1.6;
    color: var(--muted);
  }
 
  /* Listen button */
  .listen {
    display: inline-flex;
    align-items: center;
    gap: 0.9cqw;
    align-self: flex-start;
    padding: 1.4cqw 2.2cqw;
    background: var(--ink);
    color: #fff;
    border-radius: 999px;
    font-size: 1.4cqw;
    font-weight: 700;
    text-decoration: none;
  }
  .listen svg { width: 0.9cqw; height: auto; }

  @container (max-width: 560px) {
  /* Cover on top, text below */
  .card { grid-template-columns: 1fr; }
  .cover { height: auto; min-height: 0; aspect-ratio: 1; }
 
  .info { padding: 6cqw; gap: 4.5cqw; }
 
  .band  { font-size: 3.3cqw; margin-bottom: 1cqw; }
  .title { font-size: 7cqw; }
  .rank  { font-size: 9cqw; padding-left: 4cqw; }
  .rank span { font-size: 3.6cqw; margin-right: 0.5cqw; }
 
  .pills { gap: 2cqw; padding-bottom: 4.5cqw; }
  .pills li { font-size: 3.3cqw; padding: 1.4cqw 2.6cqw; }
 
  .lyric { font-size: 4.8cqw; padding-bottom: 4.5cqw; }
  .review { font-size: 4cqw; }
 
  .listen { font-size: 3.8cqw; padding: 3cqw 5.5cqw; gap: 2cqw; }
  .listen svg { width: 2.2cqw; }
}
</style>

<br>
# Some Thoughts on The Albums and EPs I Listened to in 2026
<br>
<br>
## Introduction
So I've been doing this for close to 10 years now and last year was an anomoly in that I tried to be somewhat objective in my rankings of albums by assigning scores to certain aspects such as novelty and narrative. I started this year by doing the same thing, but more than a few albums from 2026 really challenged my willingness to continue doing so, and objectivity was slowly abandoned altogether by November. <br>
Therefore I would call this less of my rankings and more "how much certain music influenced me this year". More accuratley - or cringeworthy - "the soundtrack to my year". <br>
And what can be said about my 2026? On a personal front, I got my Master's degree, started living alone for the first time, I had an unholy amount of anxiety about letting life leave me behind, and I attended more than a few funerals. <br>
An expected transition from there would be "And all that was demonstrated in the music that influenced me the most this year", but that's not the case at all. Despite so much change and successes, it feels like the most "nothing" year I have ever lived, and **that** is what is what I feel in regard to my relation to music in 2027. <br>
I can't help but compare it to last year. With the exception of my top two albums of '26, I did not fall in love with any music this year as much as I did my top 7 of '25. That's somewhat to be expected, since 2025 was the first year I tried to make this website look presentable so I tried to take things more seriously than before, yet I remain a bit shocked by how little motivation I have to experience new music these days. Maybe it's just the part of the reality of getting older in a place you feel like you're growing out of; personal traditions start to lose their meaning. <br>
Regardless, I was affected by more than a few albums on this list, even if I didn't fall in love with as many as I did last year. Here's to a brighter 2027 with more change and passion for human self expression. 

<br>
<br>
I also recorded a lot of stats and variables about the albums and tried to find correlations both to check for any bias, and out of pure curiosity. Here are some random useless pieces of info:
- **Gender**: 48% of albums were I identified as Women-led, 43% as male-led, 6% as equal, and 2% were from nonbinary artists. 
- **Popularity**: I estimated 11% of albums were from complete unknowns, 40% were from "up-and comers", 21% were from artists known within their subgenres, 17% were A-listers, and 22% were from international superstars. I
- **Format**: I listened to 93 albums and 12 EPs. 
- **Country of Origin**:
- **Genre**: Pop was overwhelmingly the most popular genre at 38%. I listened to a ton more electronic music this year compared to last, though I attribute that to the rise of sleazepop which I may have  mislabelled as differing primary genres. Rock was close behind at 13%, though that may be because I combined punk into it. ADD MORE HERE. 
- **Language**:  
- **Repeat Artists**: 
<br>
<br>

## Albums on my radar that I ended up skipping
Albums by: 
- **99 Neighbors**
- **Bruno Mars**
- **Cal1kath**
- **Fakemink**
- **Glaive**
- **Gorillaz**
- **Ive**
- **Jack White**
- **Jane Remover**
- **Jungle**
- **Kneecap**
- **Luci Gang**
- **Madonna**
- **MGNA Carta**
- **Overmono**
- **Shuta Hasanuma**
- **Snail Mail**
- **Spill Tab**
- **Thaiboy Digital**
- **Tom Misch**
- **Tommy Fleece**
- **Vince Staples**
- **Wiki**
- **Yellow Days**

<br>
<br>

## Other Artists I listened to this year
- MJ Lenderman
- EsDeeKid
- Theodora
- Michael Hedges
- Paul Winter
- Plains
- H. Pruz
- Samia
<br>
<br>

One final note: As with last year, I wrote almost all of this in a text editor which didn't have spell or grammar check, so if you see any mistakes, assume I'll correct them later. 
<br>
<br>
<br>

<!-- LIST GOES HERE -->

<!-- LIST ENDS HERE -->

<h2>My Pesonal "Vocalist of the Year" Ranking</h2>
<ul>
  <li>10. </li>
  <li>9. </li>
  <li>8. </li>
  <li>7. </li>
  <li>6. </li>
  <li>5. </li>
  <li>4. </li>
  <li>3. </li>
  <li>2. </li>
  <li>1. </li>
</ul>
<br>
<h2>My Personal "Guitarist of the Year" Ranking</h2>
<ul>
  <li> 5. </li>
  <li> 4. </li>
  <li> 3. </li>
  <li> 2. </li>
  <li> 1. </li>
</ul>
<br>
<h2>My Personal "Producer of the Year" Ranking</h2>
<ul>
  <li> 5. </li>
  <li> 4. </li>
  <li> 3. </li>
  <li> 2. </li>
  <li> 1. </li>
</ul>
<br>


  <a href="https://www.dylanrhymaun.com/writing/fun/albumsof2025.html" target="_blank" style="text-decoration: underline;">Check out my top albums of 2025!</a><br>
  <a href="https://www.dylanrhymaun.com/writing/fun/albumsof2024.html" target="_blank" style="text-decoration: underline;">Or even my top albums of 2024!</a>
  <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ" target="_blank" style="text-decoration: underline;">or 2023?</a>