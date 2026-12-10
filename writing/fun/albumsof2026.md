---
layout: default
title: "Albums of 2026"
custom_css: albumsof2025.css
---

<style>
.album {
    container-type: inline-size;
    text-align: left;            /* overrides the wrapper */
    --ink: #2c4a3e;
    --muted: #5b5f5c;
    --line: #dcdad4;
    --serif: "Atkinson Hyperlegible Next", sans-serif;
    width: max(100%, 50vw);
    position: relative;
    left: 50%;
    transform: translateX(-50%);
  }
 
  .card {
    display: grid;
    grid-template-columns: 44fr 56fr;
    background: #fbfaf7;
    color: var(--ink);
    border: 1px solid var(--line);
    line-height: 1.2;
  }
 
  /* Square cover, always */
  .cover {
    display: block;
    width: 100%;
    aspect-ratio: 1;
    object-fit: cover;
    align-self: start;
  }
 
  .info {
    padding: 4cqw;
    display: flex;
    flex-direction: column;
    gap: 2.2cqw;
    min-width: 0;
  }
 
  /* Header */
  .head { padding-bottom: 2.2cqw; border-bottom: 1px solid var(--line); }
  .title {
    margin: 0 0 1.2cqw;
    font-size: 2.3cqw;
    font-weight: 600;
    letter-spacing: 0.16em;
    text-transform: uppercase;
  }
  .meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6cqw 2cqw;
    margin: 0 0 1cqw;
    padding: 0;
    list-style: none;
    font-size: 1.05cqw;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
  .fav {
    margin: 0;
    font-size: 1.05cqw;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
 
  /* Scores: labels sit directly above values, values share one baseline */
  .scores {
    display: flex;
    justify-content: space-between;
    margin: 0;
    padding-bottom: 2.2cqw;
    border-bottom: 1px solid var(--line);
  }
  .scores div {
    display: flex;
    flex-direction: column;
    justify-content: flex-end;   /* bottom-align so 2-line labels don't push values down */
    gap: 0.5cqw;
  }
  .scores dt {
    font-size: 0.9cqw;
    font-weight: 600;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--muted);
  }
  .scores dd {
    margin: 0;
    font: 2.4cqw/1 var(--serif);
  }
 
  /* Lyric and review */
  .lyric {
    margin: 0;
    padding-bottom: 1.2cqw;
    border-bottom: 1px solid var(--line);
    font: italic 2.8cqw/1.2 var(--serif);
  }
  .review {
    margin: 0;
    font-size: 1.5cqw;
    line-height: 1.6;
    color: var(--muted);
  }
</style>

<br>
# Some Thoughts on The Albums and EPs I Listened to in 2026
<br>
<br>
## Introduction
Word

<br>
I also recorded a lot of stats and variables about the albums and tried to find correlations both to check for any bias, and out of pure curiosity. Here are some random useless pieces of info:
- **Gender**:
- **Popularity**: 
- **Format**: 
- **Country of Origin**:
- **Genre**: 
- **Language**:  
- **Repeat Artists**: 
<br>
<br>

## Artists I am not listening to
- **Madonna**
Word

- **Name**
Word

- **Name**
Word

- **Name**
Word

- **Name**
Word
<br>
<br>

## Other Artists I listened to this year
- 
<br>
<br>

One final note: As with last year, I wrote almost all of this in a text editor which didn't have spell or grammar check, so if you see any mistakes, assume I'll correct them later. 
<br>
<br>
<br>

<!-- TEST 1 -->
<article class="album">
  <div class="card">
    <img src="https://f4.bcbits.com/img/a0848761897_10.jpg" alt="Album Cover">
    <div class="info">
      <header class="head">
        <h2 class="title">Album Title - Artist/Band Name</h2>
        <ul class="meta">
          <li>Album/EP</li>
          <li>Genre</li>
          <li>Subgenre</li>
          <li>Country</li>
          <li>Popularity</li>
        </ul>
        <p class="fav">Favorite song: Song Name</p>
      </header>
      <dl class="scores">
        <div><dt>Nuance</dt><dd>X/5</dd></div>
        <div><dt>Narrative</dt><dd>X/5</dd></div>
        <div><dt>Novelty</dt><dd>X/3</dd></div>
        <div><dt>Listenability</dt><dd>X/3</dd></div>
        <div><dt>Tracklist<br>Diversity</dt><dd>X/2</dd></div>
        <div><dt>Bonus</dt><dd>X/3</dd></div>
        <div><dt>%</dt><dd>100</dd></div>
        <div><dt>Grade</dt><dd>A+</dd></div>
      </dl>
      <p class="lyric">Favorite Lyric</p>
      <p class="review">Review</p>
    </div>
  </div>
</article>

<!-- TEST 2 -->
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a0848761897_10.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Band Name</p>
          <h2 class="title">Album Title</h2>
        </div>
        <p class="rank"><span>#</span>Num</p>
      </header>
      <ul class="pills">
        <li>Primary Genre</li>
        <li>Subgenre</li>
        <li>Country</li>
        <li>Language</li>
        <li>Album/Ep</li>
      </ul>
      <p class="lyric">Favorite Lyric</p>
      <p class="review">Full review paragraph</p>
      <p class="review"><strong>Favorite Song: </strong>SongName</p>
      <a class="listen" href="LINK">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>

<h2>My Personal "Guitarist of the Year" Ranking</h2>
<ul>
  <li> 10. </li>
  <li> 9. </li>
  <li> 8. </li>
  <li> 7. </li>
  <li> 6. </li>
  <li> 5. </li>
  <li> 4. </li>
  <li> 3. </li>
  <li> 2. </li>
  <li> 1. </li>
</ul>
<br>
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
  <a href="https://www.dylanrhymaun.com/writing/fun/albumsof2025.html" target="_blank" style="text-decoration: underline;">Check out my top albums of 2025!</a><br>
  <a href="https://www.dylanrhymaun.com/writing/fun/albumsof2024.html" target="_blank" style="text-decoration: underline;">Or even my top albums of 2024!</a>
