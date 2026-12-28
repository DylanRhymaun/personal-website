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
 /*BUTTON TO SHOW/HIDE BOTTOM HALF*/
.toggle-btn {
  padding: 0.6em 1.2em;
  border: 1px solid currentColor;
  border-radius: 6px;
  background: none;
  color: inherit;
  cursor: pointer;
}

.bottom-half[hidden] {
  display: none;
}
</style>

<br>
# Some Thoughts on the Albums and EPs I Listened to in 2026
<br>
<br>
<img src="../../assets/img/memes/musicjak.png" alt="Meme">

## Introduction
So I've been doing this for close to 10 years now and last year was an anomoly in that I tried to be somewhat objective in my rankings of albums by assigning scores to certain aspects such including novelty, narrative, etc. I started this year by doing the same thing, but more than a few albums from 2026 really challenged my willingness to continue doing so, and objectivity was slowly abandoned altogether by November. <br>
Therefore I would call this less of my rankings and more "how much certain music influenced me this year". More accuratley - or cringeworthy - "the soundtrack to my year". <br>
And what can be said about my 2026? On a personal front, I got my Master's degree, started living alone for the first time, I had an unholy amount of anxiety about letting life leave me behind, had a few job interviews, and attended more than a few funerals. I feel like it was a big growth year for me where I matured much more than in years prior, yet with that came a loss of some intangible aspect of what made me who I am. Still figuring that one out. <br>
An expected transition from there would be "And all that was demonstrated in the music that influenced me the most this year", but that's not the case at all. Despite so much change and successes, it feels like the most "nothing" year I have ever lived, and **that** is what is what I feel in regard to my relation to music in 2027. <br>
I can't help but compare it to last year. With the exception of my top two albums of '26, I did not fall in love with any music this year as much as I did my top 7 of '25. That's somewhat to be expected, since 2025 was the first year I tried to make this website look presentable which made me take things more seriously than before, yet I remain a bit shocked by how little motivation I have to experience new music these days. Maybe it's just the part of the reality of getting older in a place you feel like you're growing out of; personal traditions start to lose their meaning when you're so focused on doing anything to get ahead. <br>
Regardless, I was affected by more than a few albums on this list, even if I didn't fall in love with as many as I did last year. Here's to a brighter 2027 with a more change, more passion for self expression, and more humanity. 
<br>
<br>

## Stats and whatnot
- **Popularity**: I estimated 11% of albums were from complete unknowns, 40% were from "up-and comers", 21% were from artists known within their subgenres, 17% were A-listers, and 22% were from international superstars. 
<img src="../../assets/img/Graphs/2026pop.png" alt="Graph">
- **Country of Origin**: Over half of the artists I listened to this year were American, with British artists following at 17% and Australia at 6%. It was a terrible year for Kpop but SK tied with Australia. Other one-offs included Sweden, Norway, Germany, Brazil, New Zealand, Slovakia, and Japan. 
<img src="../../assets/img/Graphs/2026country.png" alt="Graph">
- **Genre**: Pop was overwhelmingly the most popular genre at 38%. I listened to a ton more electronic music this year compared to last, though I attribute that to the rise of sleazepop which I may have  mislabelled as differing primary genres. Rock was close behind at 13%, though that may be because I combined punk into it. 
<img src="../../assets/img/Graphs/2026genre.png" alt="Graph">
- **Format**: I listened to 93 albums and 12 EPs. 
<br>
<br>

## Albums on my radar that I ended up skipping
Albums by: 
- 99 Neighbors
- Bruno Mars
- Cal1kath
- Fakemink
- Glaive
- Gorillaz
- Ive
- Jack White
- Jane Remover
- Jungle
- Kneecap
- Madonna
- MGNA Carta
- Overmono
- Shuta Hasanuma
- Snail Mail
- Thaiboy Digital
- Tom Misch
- Tommy Fleece
- Vince Staples
- Wiki
- Yellow Days

<br>
<br>

Two final notes: (1) As with last year, I wrote almost all of this in a text editor which didn't have spell or grammar check, so if you see any mistakes, assume I'll correct them later. (2) Despite this looking fresh as fuck, no AI was used excluding a couple instances of bug fixing. Shoot me. 
<br>
<br>
<br>

<button id="toggle-more" class="toggle-btn" aria-expanded="false" aria-controls="more">Show bottom 51</button>
<br>
<br>

<div class="bottom-half">
<!-- LIST GOES HERE -->
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTnmGP0PK8Ilxcp1Q5GboGghgVxYMelg8Qi29nkmO45qA&s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Ninajirachi</p>
            <h2 class="title">I Love My Computer, All My Friends are Inside It</h2>
          </div>
          <p class="rank"><span>#</span>X</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>EDM</li>
          <li>Australia</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">J'ai envie de fuck mon ordinateur</p>
        <p class="review">A remix album of what I consider to be the pinnacle of the genre.</p>
        <p class="review"><strong>Favorite Song: </strong>Fuck Mon Ordinateur</p>
        <a class="listen" href="https://www.youtube.com/watch?v=RZw2wH82KTQ&pp=ygUabmluYWppcmFjaGkgTW9uIE9yZGluYXRldXI%3D">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTsBXLfpCT2k8BGTDWLHyAQIOkiCYKyq4z8jvpdSFvjPQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Turnstile</p>
            <h2 class="title">Never Enough: Versions</h2>
          </div>
          <p class="rank"><span>#</span>X</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Hardcore</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Finally I can see it
  These birds not meant to fly alone</p>
        <p class="review">Covers of Turnstile's impeccable 2025 album.</p>
        <p class="review"><strong>Favorite Song: </strong>Birds (Slayyter Version)</p>
        <a class="listen" href="https://www.youtube.com/watch?v=XaMlVX668tI">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRXC3DSqXbNYmdRj_gmpTtzDBgcwOhiKFNx7yY-zt9Yeg&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">No.006</p>
            <h2 class="title">001</h2>
          </div>
          <p class="rank"><span>#</span>X</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>PC Music</li>
          <li>China</li>
          <li>Chinese</li>
          <li>EP</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">An EP preview for an album this duo would go on to release later in the year. It is distinct from the album minus one track, but that, combined with my difficulty understanding and discerning Mandarin makes this difficult to rank amongst other, more distinct projects.</p>
        <p class="review"><strong>Favorite Song: </strong>uang1zh.iao3d</p>
        <a class="listen" href="https://www.youtube.com/watch?v=7FRpjnpF4A0">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/6af4c94ec1e733ba34a283c6/1:1/w_450%2Cc_limit/2hollis%2520Pirouette.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">2Hollis</p>
            <h2 class="title">Pirouette</h2>
          </div>
          <p class="rank"><span>#</span>X</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>Sleazepop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">With you, I want to do what spring does to the trees</p>
        <p class="review">Didn&#x27;t spend enough time on it to form a strong enough opinion. It&#x27;s a louder, more metal version of what 2Hollis has released in the past, though every extra layer of sound further muddies my understanding of what it is.</p>
        <p class="review"><strong>Favorite Song: </strong>Pressure</p>
        <a class="listen" href="https://www.youtube.com/watch?v=fZOQrZszU24">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS1T5AZMrUZLR_ITShRWqxoQEf6OrzW_bGw5nUzjkrMCa6p7ADGggbyqcvl&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Young the Giant</p>
            <h2 class="title">Victory Garden</h2>
          </div>
          <p class="rank"><span>#</span>X</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Alt Rock</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Hope you remember me, under the shade under the evergreen</p>
        <p class="review">Didn&#x27;t spend enough time on it to form a strong enough opinion. Very &quot;in one ear and out the other&quot; music which doesn&#x27;t begin to achieve any hook their older work produced. There might be something important being said here, but I would fall asleep again trying to find it.</p>
        <p class="review"><strong>Favorite Song: </strong>Different Kind of Love</p>
        <a class="listen" href="https://www.youtube.com/watch?v=z0q7V9AasBI">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRPyNI_DlGYGCQ1H_z5krMSP2DqAsAOgBhlkbYCeZSlyQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Ryan Beatty</p>
            <h2 class="title">Sweet Fortune</h2>
          </div>
          <p class="rank"><span>#</span>X</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Soft Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">Didn&#x27;t spend enough time on it to form a strong enough opinion. I wish it had more teeth. </p>
        <p class="review"><strong>Favorite Song: </strong>Secret Language</p>
        <a class="listen" href="https://www.youtube.com/watch?v=O6mRxDItyWQ">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27388cd814fbed16ea0bdd28136" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Molly Santana</p>
            <h2 class="title">Black Punk</h2>
          </div>
          <p class="rank"><span>#</span>101</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Rage Rap</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
          <li>Is like... Playboi Carti</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">I had no prior familiarity with this artist but I gave this a listen because I was on a long drive, Spotify had it on the front page, and I thought the album cover was somewhat interesting. The second good thing I can say about it besides the good album cover is that the diversity of sounds on here is very respectable. Problem is, it&#x27;s a diverse sampling of inauthentic, half-baked bullshit.</p>
        <p class="review"><strong>Favorite Song: </strong>N/A</p>
        <a class="listen" href="https://www.youtube.com/watch?v=nYCpOY9J_QY">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://upload.wikimedia.org/wikipedia/en/8/86/Miley_-_Bass_Persuades.png?utm_source=en.wikipedia.org&amp;utm_campaign=index&amp;utm_content=original" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Miley Cyrus</p>
            <h2 class="title">Bass Pursuades</h2>
          </div>
          <p class="rank"><span>#</span>100</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Pop Rock</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I've got my own god. He drives a fast car.</p>
        <p class="review">Holy fall off. Absolutely painful listen. I can&#x27;t even find the words to describe what Miley could have been going for here.</p>
        <p class="review"><strong>Favorite Song: </strong>Different Religion</p>
        <a class="listen" href="https://www.youtube.com/watch?v=966zTPOgf7c">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273dfa17fad7f190c901603270e" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">BTS</p>
            <h2 class="title">Arirang</h2>
          </div>
          <p class="rank"><span>#</span>99</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>South Korea</li>
          <li>Korean</li>
          <li>Album</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">My fault for giving them a chance. &quot;Swim&quot; is decent enough though, and having one good song is more than I can say about the prior albums. &lt;br&gt;
  As a side, it&#x27;s a real shame everyone in BTS is obligated to go along with... whatever they do right. I still haven&#x27;t figured out what that is in terms of why audiences love them. I do really enjoy the solo work of RM and Suga though, hence why I gave this an honest shot in the first place despite hating much of what I&#x27;ve heard from the collective in the past.</p>
        <p class="review"><strong>Favorite Song: </strong>Swim</p>
        <a class="listen" href="https://www.youtube.com/watch?v=b4iVv91Z6lY">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273ba49265ab7b0d9a6fa01ddfa" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Joji</p>
            <h2 class="title">Piss in the Wind</h2>
          </div>
          <p class="rank"><span>#</span>98</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>Alt R&amp;B</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">BOOOOOOOOO&lt;br&gt;
  Bro needs to get a new schtick.&quot;Past Won&#x27;t Leave My Bed&quot; is still pretty decent (along with its stellar music video) but the album as a whole feels so overdone in the context of his previous work.</p>
        <p class="review"><strong>Favorite Song: </strong>Past Won&#x27;t Leave My Bed</p>
        <a class="listen" href="https://www.youtube.com/watch?v=acA8Rr3gEco">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27361eea484e31bca065904f1c6" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Illit</p>
            <h2 class="title">Mamihlapinatapai</h2>
          </div>
          <p class="rank"><span>#</span>97</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>South Korea</li>
          <li>Korean</li>
          <li>EP</li>
        </ul>
        <p class="lyric">Who's your bias? I'm your bias.</p>
        <p class="review">Welp, they finally missed. Illit&#x27;s lamest release by quite a stretch that also falls victim to the gnarlification virus (pop artists seeking virality through their music through any means possible - see &quot;Gnarly&quot; by Katseye and &quot;Sphagetti&quot; by Le Sserafim, amongst others).</p>
        <p class="review"><strong>Favorite Song: </strong>Paw, Paw!</p>
        <a class="listen" href="https://www.youtube.com/watch?v=IZUFk_GdS9Y&amp;pp=ygUNaWxsaXQgcGF3IHBhdw%3D%3D">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://upload.wikimedia.org/wikipedia/en/7/71/Le_Sserafim_-_Pureflow_Part_1.jpg?utm_source=en.wikipedia.org&amp;utm_campaign=index&amp;utm_content=original" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Le Sserafim</p>
            <h2 class="title">Pureflow</h2>
          </div>
          <p class="rank"><span>#</span>96</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>South Korea</li>
          <li>Korean</li>
          <li>Album</li>
        </ul>
        <p class="lyric">So I choose iffy iffy</p>
        <p class="review">You cannot interpolate the macarena and expect me to take you seriously. Pure Sphagetti/Gnarglification slop apart from one or two tracks. Really sad state of affairs in Kpop right now.</p>
        <p class="review"><strong>Favorite Song: </strong>Iffy Iffy</p>
        <a class="listen" href="https://www.youtube.com/watch?v=nMx-tMPidK4&amp;pp=ygUVaWZmeSBpZmZ5IGxlIHNzZXJhZmlt0gcJCcQIAYcqIYzv">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT5iisSKpuvbWZRI6z2ayrNdYaj8Zz877N9QcfWaG77hw&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Cameron Winter</p>
            <h2 class="title">Live from Carnegie Hall</h2>
          </div>
          <p class="rank"><span>#</span>95</p>
        </header>
        <ul class="pills">
          <li>Singer Songwriter</li>
          <li>Chamber Folk</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">It was a long day for Jesus and a quiet night in California</p>
        <p class="review">I am a huge Cameron Winter and Geese defender but this was a terrible experience. So drawn out and overdramatic, with new songs that feel thrown in rather than having any cohesion with the rest of his discography, and worst of all, an audience who had little respect for the format things were being presented in. This did not have to be made.</p>
        <p class="review"><strong>Favorite Song: </strong>Love Takes Miles</p>
        <a class="listen" href="https://www.youtube.com/watch?v=14iiqoTQDx8&amp;pp=ygUcY2FtZXJvbiB3aW50ZXIgY2FybmVnaWUgaGFsbA%3D%3D">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://thumb.wikimedia.org/wikipedia/en/thumb/3/31/The_Core_album_cover.jpeg/250px-The_Core_album_cover.jpeg?utm_source=en.wikipedia.org&amp;utm_campaign=parser&amp;utm_content=thumbnail" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">XG</p>
            <h2 class="title">The Core</h2>
          </div>
          <p class="rank"><span>#</span>94</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>Japan</li>
          <li>English</li>
          <li>Album</li>
          <li>Is like... Aespa</li>
        </ul>
        <p class="lyric">Rolled up in it, windows tinted. Can't see through it, but they know who’s in it.</p>
        <p class="review">A worthy followup to 2024&#x27;s &lt;i&gt;Awe&lt;/i&gt;, but has more than a few duds and is overall very unsurprising.</p>
        <p class="review"><strong>Favorite Song: </strong>Gala</p>
        <a class="listen" href="https://www.youtube.com/watch?v=8cEdndsuzSE&amp;pp=ygUHeGcgZ2FsYQ%3D%3D">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSMD5fYeu_EM9fE5hWuU4f8vZgLdMFD0Xw5721-DvkCoTnMaX6YGtgix42e&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Kacey Musgraves</p>
            <h2 class="title">Middle of Nowhere</h2>
          </div>
          <p class="rank"><span>#</span>93</p>
        </header>
        <ul class="pills">
          <li>Country</li>
          <li>Pop Country</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I got the bacon and no one to bring it home to</p>
        <p class="review">Unfortunate snoozefest. I think Kacey needed a lot more time to figure out what she wanted this album to be, because what it is is a big pile of nothing.</p>
        <p class="review"><strong>Favorite Song: </strong>Believe in Ghosts</p>
        <a class="listen" href="https://www.youtube.com/watch?v=5aXZ0fjAiho">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTFoKDNDy178JidUtAjvekOI46pIbjvKxk7nx3_tRHmEQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Los Thuthanaka</p>
            <h2 class="title">Wak&#x27;a</h2>
          </div>
          <p class="rank"><span>#</span>92</p>
        </header>
        <ul class="pills">
          <li>Collage</li>
          <li>Epic Collage</li>
          <li>USA</li>
          <li>N/A</li>
          <li>EP</li>
        </ul>
        <p class="lyric">[Instrumental]</p>
        <p class="review">It is what it is. Los Thuthanaka is a sibling duo that released a couple projects last year, the collaboration of which was Pitchfork&#x27;s album of the year. The other, &quot;Edits&quot;, a solo project by one of the siblings Elysia Crampton AKA Chiquimamani Condori, was one of the most unique and exciting albums I&#x27;ve ever heard in my life. I wasn&#x27;t as big of a fan of their collaborative work, so I shouldn&#x27;t be so surprised that this didn&#x27;t hit with me, but I can&#x27;t say it isn&#x27;t still experimental. I just wish they made it more enjoyable.</p>
        <p class="review"><strong>Favorite Song: </strong>Quta</p>
        <a class="listen" href="https://www.youtube.com/watch?v=fgvyrFE2Tr4">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8JSkvlLKr3afGywCiu11DGYrWHL9itFmVUW90YNOx8A&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Chuu</p>
            <h2 class="title">XO, My Cyberlove</h2>
          </div>
          <p class="rank"><span>#</span>91</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>South Korea</li>
          <li>Korean</li>
          <li>Album</li>
          <li>Is like... Loona</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">Cute, but not going to blow you away apart from a few vocal moments. I like her though. She&#x27;s cute and you can tell the music isn&#x27;t 100% corporatized. Maybe 85%.</p>
        <p class="review"><strong>Favorite Song: </strong>Canary</p>
        <a class="listen" href="https://www.youtube.com/watch?v=9-CMEIj0M0s">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273889023c7c97a27ed5ab070df" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Kim Petras</p>
            <h2 class="title">Detour</h2>
          </div>
          <p class="rank"><span>#</span>90</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Recession Pop</li>
          <li>Germany</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Freak it if you have no job</p>
        <p class="review">I like Kim Petras but this album is caked in inconfidence and immitation. I was almost charmed by the strikingly memory-laced &quot;Jeep&quot; but that was short lived.</p>
        <p class="review"><strong>Favorite Song: </strong>Jeep</p>
        <a class="listen" href="https://www.youtube.com/watch?v=V_-rrLLkxas">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273f595e5f39c4050805de5caf5" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Isaiah Rashad</p>
            <h2 class="title">It&#x27;s Been Awful</h2>
          </div>
          <p class="rank"><span>#</span>89</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Rap R&amp;B</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">But it's the same shit, the rock, a pocket full of knots</p>
        <p class="review">This album is in a lot of list&#x27;s top 20, but I don&#x27;t really get the hype. It&#x27;s not bad or unenjoyable, but it landed a bit flat for me.</p>
        <p class="review"><strong>Favorite Song: </strong>Same Sh!t</p>
        <a class="listen" href="https://www.youtube.com/watch?v=z_8vbppalKo">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSSM7UKvvcIy0TvfdviAVprVrNiv5drIJC11lrNPDB8lQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Kelela</p>
            <h2 class="title">New Avatar</h2>
          </div>
          <p class="rank"><span>#</span>88</p>
        </header>
        <ul class="pills">
          <li>R&amp;B</li>
          <li>Album</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">Like &quot;it&#x27;s Been Awful&quot;, a lot of people liked this album but I found it a bit forgettable. I think it just takes a lot to get me to listen to R&amp;B casually. Stronger second half though.</p>
        <p class="review"><strong>Favorite Song: </strong>The Bridge</p>
        <a class="listen" href="https://www.youtube.com/watch?v=DrjRQyQFGh4">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/69d53f3b3f2d2d0aab878103/master/pass/The-Strokes-Reality-Awaits.jpeg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">The Strokes</p>
            <h2 class="title">Reality Awaits</h2>
          </div>
          <p class="rank"><span>#</span>87</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Alt Rock</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I heard that twenty fucking years ago, I did
  Fantano, word for word, when I was a kid</p>
        <p class="review">Julian Casablancas needs to give up on the autotune. While I appreciate the band trying to sound distinct and evolve somewhat while still retaining the sound they&#x27;re known for, much of this record was not pleasant to listen to.</p>
        <p class="review"><strong>Favorite Song: </strong></p>
        <a class="listen" href="https://www.youtube.com/watch?v=Yl6F10Bm44Q&amp;pp=ygULdGhlIHN0cm9rZXM%3D">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQmqJkU1Tld1A4kXdyUxl6vjcsQVWljOKzMdJm2uaZkWAuQvUQY5DoLKjQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Hemlocke Springs</p>
            <h2 class="title">The Apple Tree Under the Sea</h2>
          </div>
          <p class="rank"><span>#</span>86</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Art Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Sometimes I think I should avoid the simpleness of fraternizing paranoia</p>
        <p class="review">One of those rankings I feel bad for because I have a high opinion of the artist overall, but something about this project made it feel very messy.</p>
        <p class="review"><strong>Favorite Song: </strong>Sever the Blight</p>
        <a class="listen" href="https://www.youtube.com/watch?v=-XQTrLq6M8Y">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR2UVOmYsw94iiS-6HDAN1-CGlsbKoPk9NpwKPUI4O5pA&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Jessie Ware</p>
            <h2 class="title">Superbloom</h2>
          </div>
          <p class="rank"><span>#</span>85</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Pop Soul?</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I don't need faster, I need stronger</p>
        <p class="review">This lady is too damn horny!</p>
        <p class="review"><strong>Favorite Song: </strong></p>
        <a class="listen" href="https://www.youtube.com/watch?v=blH4xUJmq88">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQNqkdXNHpGThPZEJm5b-gXi3xyFH2oWhIWRR_9E6xcrQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Willow</p>
            <h2 class="title">Petal Rock Black</h2>
          </div>
          <p class="rank"><span>#</span>84</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Afrofuturism</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">It&#x27;s not a fantasy to be who you are,
  It&#x27;s not a fantasy to live like the water does</p>
        <p class="review">Lacks much single power that we know Willow is capable of putting out.</p>
        <p class="review"><strong>Favorite Song: </strong>Holy Mystery</p>
        <a class="listen" href="https://www.youtube.com/watch?v=l1jwdHlBDN8">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqt_D96MfO3tM1DSMcW8ym0T6YYVv7qeLlr--9KM_qJw&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Shearling</p>
            <h2 class="title">Don&#x27;t Look at Me the Way a Dog Might Look at Your Leg</h2>
          </div>
          <p class="rank"><span>#</span>83</p>
        </header>
        <ul class="pills">
          <li>Folk</li>
          <li>Folk-Gothic</li>
          <li>USA</li>
          <li>English</li>
          <li>EP</li>
        </ul>
        <p class="lyric">"I have no offering for kneeling men upon the ground.<br>Only thoughts I've thrown from acres colliding with their plows."</p>
        <p class="review">Terrifying!</p>
        <p class="review"><strong>Favorite Song: </strong>Believe Me</p>
        <a class="listen" href="https://www.youtube.com/watch?v=qMjjb0aWCgk">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRbtlTjCW2hvfizFLm7_-ijFwcXKOo--0cmX2j5gWQiE4xWDBGJkL3htvQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Asap Rocky</p>
            <h2 class="title">Don&#x27;t Be Dumb</h2>
          </div>
          <p class="rank"><span>#</span>82</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>USA</li>
          <li>English</li>
          <li>Albm</li>
          <li>Is like... Doechii</li>
        </ul>
        <p class="lyric">Superstar, jazz man, no guitar, rockstar</p>
        <p class="review">&quot;Oh I&#x27;m Asap Rocky, I&#x27;m married to Rihanna and have a lot of money. Oh I haven&#x27;t released an album in seven years? I guess I&#x27;ll throw something together and make my fans wait. Hey fans! I have a lot of money and model sometimes! Oh did I mention I&#x27;m married to Rihanna? Also I&#x27;m a normal person and wouldn&#x27;t cheat on my wife Rihanna.&quot; 
  I have never been much of an Asap Rocky fan, but I enjoyed 2018&#x27;s &lt;i&gt;Testing&lt;/i&gt; and I really dug the couple of singles he dropped post-pandemic. Those two singles didn&#x27;t make it on this album, and trust me I would be bumping up the score quite a bit if they had, as I could actually tell what was going on in those songs compared to the vocal slop that was served to me on &lt;i&gt;DbD&lt;/i&gt;. 
  Lyrics and performance are absolutely the biggest drawbacks of this album. The man had seven years an as much influence as any artist on earth, and decided to write songs about... frankly nothing. &quot;Helicopter&quot; is the most popular and the hardest track from the album and has a pretty solid beat, but has no purpose or substance. There&#x27;s multiple lines about shoes and the chorus just repeats a boring rager line. He tries to flow into that chorus with an attempt at cleverness, but that comes out as &quot;Who get more pussy than a lesbian? Hangin&#x27; from the helicopter, Spider-Man.&quot; Ok, sure. 
  Even attempts at important topics fall flat. &quot;Whiskey (Release Me)&quot; is one of my favorite songs thanks to the beat and feature from Gorrillaz&#x27; Damon Albarn, and succeeds at creating a visceral soundscape of a hangover after a crazy, sex-fueled evening, and struggling to replace her (alcohol). At least, that&#x27;s how I took it. The problem is that Rocky owns a whiskey brand. Rocky mumbles through this song as well, so I wouldn&#x27;t blame you for not getting the story out of it anyways. 
  I could go through every song on here and make similar critiques. It&#x27;s either a song about nothing or a pass at being intellectual but making mistakes in key parts of the execution. Very dissapointing, even as someone who didn&#x27;t really care for him to begin with.</p>
        <p class="review"><strong>Favorite Song: </strong>Robbery</p>
        <a class="listen" href="https://www.youtube.com/watch?v=g1-46Nu3HxQ&amp;pp=ygUVYXNhcCByb2NreSBoZWxpY29wdGVy">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/69728b35c76e12ecfc1f2f23/1:1/w_450%2Cc_limit/Trying-Times-Album-Cover.jpeg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">James Blake</p>
            <h2 class="title">Trying Times</h2>
          </div>
          <p class="rank"><span>#</span>81</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">What are you doing the rest of your life?</p>
        <p class="review">James&#x27; most listenable project, but also his least thought provoking.</p>
        <p class="review"><strong>Favorite Song: </strong>Rest of Your Life</p>
        <a class="listen" href="https://www.youtube.com/watch?v=59vWAL_RXJE">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27373fe8f78133608dee4f3a5bd" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">JPEGMafia</p>
            <h2 class="title">Experimental Rap</h2>
          </div>
          <p class="rank"><span>#</span>80</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Experimental Rap</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I&#x27;m racist</p>
        <p class="review">There&#x27;s a lot of frames you could look at this album through. In the context of Peggy&#x27;s discography, it&#x27;s distinct from his past albums - grimier, angrier, glitchier, more electronic. As an individual album, disregarding my assumptions of Peggy as an artist, it&#x27;s shocking, passionate, and has the god tier production one could only expect from JPEG. On the backs of his last album *I Lay Down My Life For You*, however, it makes apparent many of his flaws and lack of development lyrically and vocally between projects. If you are at all familiar with Peggy&#x27;s work, this may feel like a self parody. 
  While I stand by my complaints I also recognize that I only say those things because I hold Peggy in such high regard as an artist (like I did with Kendrick&#x27;s *GNX* which did end up growing on me a lot). In reality, this is still one of the year&#x27;s most intense and thought provoking albums, and I&#x27;m not falling off the train even if it&#x27;s not my favorite release by him. Hopefully in the future he leans more into his ethereal side, since I don&#x27;t think he can get any deeper and darker than this.</p>
        <p class="review"><strong>Favorite Song: </strong>GYBB</p>
        <a class="listen" href="https://www.youtube.com/watch?v=dosF5efl6bg">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i.scdn.co/image/ab67616d0000b2738939f06799be6f1446879860" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Cap1talA</p>
            <h2 class="title">Grace 4 Da Hungry</h2>
          </div>
          <p class="rank"><span>#</span>79</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Grime</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">Pretty classic UK rap album, but not many standout moments, and has some confusing political takes as well in some areas. I highly recommend the off-album single &quot;24s&quot; though.</p>
        <p class="review"><strong>Favorite Song: </strong>Walk</p>
        <a class="listen" href="https://www.youtube.com/watch?v=wdZMx9KqYtc">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a0615285787_10.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Cyst, Iglooghost, Daisy*</p>
            <h2 class="title">ᲘᲘ</h2>
          </div>
          <p class="rank"><span>#</span>78</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Grime</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">You can squeak rubbish up on stage with a mic
  And we can finally put our little group on a track</p>
        <p class="review">Decent electronic grime album with a distinct narrative, but overall somewhat sonically forgettable.</p>
        <p class="review"><strong>Favorite Song: </strong>Pest</p>
        <a class="listen" href="https://www.youtube.com/watch?v=NRlht7SXx3I&amp;pp=ygUPY3lzdCBpZ2xvb2dob3N0">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/6a691240f138122eadb95b76/1:1/w_320,c_limit/26UMGIM51129.rgb%20(1).jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Ariana Grande</p>
            <h2 class="title">Petal</h2>
          </div>
          <p class="rank"><span>#</span>77</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Good luck on your way to Hell</p>
        <p class="review">One of those albums that is not at all bad, but not worth a second listen unless you are deeply invested in the artist as a person. Also an example of an artist&#x27;s personal circumstances overshadowing the content she&#x27;s putting out here. Unfortunately, those two statements are tied in ways that make it difficult to look at the album objectively, even if you are just a casual fan.</p>
        <p class="review"><strong>Favorite Song: </strong>Oh Well</p>
        <a class="listen" href="https://www.youtube.com/watch?v=afSgBNwmZrQ">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://upload.wikimedia.org/wikipedia/en/c/c9/9_Months_50_Hours.jpg?utm_source=en.wikipedia.org&amp;utm_campaign=index&amp;utm_content=original" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Fred Again &amp; Latin Mafia</p>
            <h2 class="title">9 Months and 50 Hours</h2>
          </div>
          <p class="rank"><span>#</span>76</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>Progressive House</li>
          <li>Various</li>
          <li>Spanish</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I don&#x27;t know how it feels what&#x27;s going on with me (If you&#x27;re here, it&#x27;s not that bad)</p>
        <p class="review">Fred&#x27;s most ethereal album, which is it&#x27;s biggest problem when combined with Latin Mafia&#x27;s often sleepy vocals. Will we see the pandemic era Fred ever again? Should we?</p>
        <p class="review"><strong>Favorite Song: </strong>Film Scene Sountrack</p>
        <a class="listen" href="https://www.youtube.com/watch?v=mDtud5fLgFQ">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a0334175411_10.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Ciaran</p>
            <h2 class="title">Róisín</h2>
          </div>
          <p class="rank"><span>#</span>75</p>
        </header>
        <ul class="pills">
          <li>R&amp;B</li>
          <li>Ireland</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">If it takes a heartbeat to breathe again, then time is taking far too long</p>
        <p class="review">In one ear and out the other. Been listening to Ciaran for over a decade now and while he has some legendary songs under his belt, I worry if he&#x27;s peaked. Then again, I can&#x27;t be sure if those peaks were actually as good as I remember, or if they were only good in the context of the rap albums they appeared on. Guess we&#x27;ll never know.</p>
        <p class="review"><strong>Favorite Song: </strong>Galvarino</p>
        <a class="listen" href="https://www.youtube.com/watch?v=SJttKE1-Ocw">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR3sWZHD9vNQrOvo7_oZq9c1fYNGOuSKY8U92c9ecq_sg&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Illit</p>
            <h2 class="title">Break Even</h2>
          </div>
          <p class="rank"><span>#</span>74</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>South Korea</li>
          <li>Korean</li>
          <li>EP</li>
        </ul>
        <p class="lyric">I wanna riot, I wanna roar
  I hate you more, more, more</p>
        <p class="review">Better than their earlier EP this year, with &quot;Pop&quot; and &quot;More&quot; being two of my favorite songs they&#x27;ve ever put out - but I feel like every Illit EP lacks cohesion and art direction. This feels like a throwaway to them despite it being possible for them to spin it into an actually solid project.</p>
        <p class="review"><strong>Favorite Song: </strong>More</p>
        <a class="listen" href="https://www.youtube.com/watch?v=Y0TD0aFSy9c&amp;pp=ygUJaWxsaXQgcG9w">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRSNp7_jChWyLc2wt_xVs76e1qbiykq-7SzCBJ1DAoC-PWv12H4mC2lSwfc&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Various Artists</p>
            <h2 class="title">Help(2)</h2>
          </div>
          <p class="rank"><span>#</span>73</p>
        </header>
        <ul class="pills">
          <li>Other</li>
          <li>N/A</li>
          <li>Various</li>
          <li>English</li>
          <li>Mixtape</li>
        </ul>
        <p class="lyric">So when I tell you that I think you&#x27;re a parasite too
  You&#x27;re not the same as me</p>
        <p class="review">(Mostly) Throwaways for a good cause. There&#x27;s a couple gems in the mix though.</p>
        <p class="review"><strong>Favorite Song: </strong>Parasite</p>
        <a class="listen" href="https://www.youtube.com/watch?v=43SEZbjSkF8&amp;pp=ygUYcGFyYXNpdGUgZW5nbGlzaCB0ZWFjaGVy">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/69e8dc5bcb99711ba84a7e48/master/w_1280%2Cc_limit/hRH4SI2Q.jpeg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Boards of Canada</p>
            <h2 class="title">Inferno</h2>
          </div>
          <p class="rank"><span>#</span>72</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Uh, quite often, quite often, I found, I found myself being, uh, pretty violent</p>
        <p class="review">Bit too spooky for my tastes, but I could see how some dub techno heads could be in love with it.</p>
        <p class="review"><strong>Favorite Song: </strong>Father and Son</p>
        <a class="listen" href="https://www.youtube.com/watch?v=0gVuRo5kicY">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRS6X2IXWwVKx9dZL_55PvXxnqOm7Zv0geC4kZDfbCwLg&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">The Avalanches</p>
            <h2 class="title">No Bad Memories</h2>
          </div>
          <p class="rank"><span>#</span>71</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>Australia</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">I&#x27;ll be waiting all everlong
  It&#x27;s piercing me, the hours going on and on</p>
        <p class="review">More than a few great songs on here including one of my favorite songs of the year, but I can&#x27;t help but feeling like the world has moved on from this self aware sampling style. With every other song being a &quot;scroll through the radio&quot; mix, it just felt like uninspired and done-before slop to me by the end.</p>
        <p class="review"><strong>Favorite Song: </strong>Can&#x27;t Get Over Losing You</p>
        <a class="listen" href="https://www.youtube.com/watch?v=x4rlDzJshXY">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/696920a069cf3396a0494fb0/1:1/w_450%2Cc_limit/Kiss%2520All%2520The%2520Time%2520Disco%2520Occasionally%2520Cover.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Harry Styles</p>
            <h2 class="title">Kiss All the Time, Disco Occasionally</h2>
          </div>
          <p class="rank"><span>#</span>70</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Pop</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">&quot;I&#x27;ve known you for ages,&quot; it&#x27;s all that I&#x27;ve heard
  My friends are in love with American girls</p>
        <p class="review">I&#x27;d go as far as to call it &quot;good&quot;, but I can&#x27;t help but feel like Harry needs to spread his wings more genre-wise if he wants to be the artist that he clearly seeks to become.</p>
        <p class="review"><strong>Favorite Song: </strong>American Girl</p>
        <a class="listen" href="https://www.youtube.com/watch?v=o6jQo3-iCao">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQNd-55p-Vme7-gRgTPKUzOO6z2Ukjf91fltMqKZDlimUd45I6nYQUgKy4&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Skrillex</p>
            <h2 class="title">SOMA</h2>
          </div>
          <p class="rank"><span>#</span>69</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>USA</li>
          <li>Portugese</li>
          <li>Album</li>
        </ul>
        <p class="lyric">N/A</p>
        <p class="review">Probably my favorite Skrillex album ever due to how cohesive it is.Sonically, that is. I could not make out the meaning for 90% of the lyrics when translated.</p>
        <p class="review"><strong>Favorite Song: </strong>Thistle</p>
        <a class="listen" href="https://www.youtube.com/watch?v=H_xGGEMsZBU">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/6a06254d12ba97b357b7994a/1:1/w_450%2Cc_limit/Naomi%2520Scott%2520-%2520F.I.G.%2520album%2520art.png" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Naomi Scott</p>
            <h2 class="title">F.I.G.</h2>
          </div>
          <p class="rank"><span>#</span>68</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Easy does it, she&#x27;s the sun and you&#x27;re the comet</p>
        <p class="review">Kinda like if M*chael J*ckson crossed over with Tinashe. A great listen but only one song stayed in rotation for me.</p>
        <p class="review"><strong>Favorite Song: </strong>Gracie</p>
        <a class="listen" href="https://www.youtube.com/watch?v=S-eq46TXrdM">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a1807807469_16.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">mary in the junkyard</p>
            <h2 class="title">Role Model Hermit</h2>
          </div>
          <p class="rank"><span>#</span>67</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Alt Rock</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">And there is nothing to see here
  Except sweetness</p>
        <p class="review">Amazing, unique voice, but ran out of steam towards the end. Still a couple of great singles off this though.</p>
        <p class="review"><strong>Favorite Song: </strong>Blood</p>
        <a class="listen" href="https://www.youtube.com/watch?v=CMpGlmD3GaU">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTyCgFuIjCmnc3f_TwLlcww_4Mhhwpi1UHMs9tLYPnlhw&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Sassy 009</p>
            <h2 class="title">Dreamer+</h2>
          </div>
          <p class="rank"><span>#</span>66</p>
        </header>
        <ul class="pills">
          <li>Electronic</li>
          <li>Norway</li>
          <li>English</li>
          <li>Album</li>
          <li>Is like... Blood Orange</li>
        </ul>
        <p class="lyric">But-butterflies fly to the top
  Heaven is close enough</p>
        <p class="review">My first listen of 2026. &quot;Butterflies&quot; stuck with me through the entire year, but sadly my memory can&#x27;t recall a single other song.</p>
        <p class="review"><strong>Favorite Song: </strong>Butterflies</p>
        <a class="listen" href="https://www.youtube.com/watch?v=V0Xn51igh0c">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a2364078241_10.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Phoebe Bridgers</p>
            <h2 class="title">Lost Weekend</h2>
          </div>
          <p class="rank"><span>#</span>65</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Soft Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Don&#x27;t die Bobby, before I die
  It feels so  good to have you in my life</p>
        <p class="review">Objectively good album with a couple of high points, but I&#x27;ve come to accept that Phoebe just doesn&#x27;t make music for me and that&#x27;s ok. Every song is tagged with hashtags like &quot;hopeless&quot;, &quot;gloom&quot;, &quot;sad girl&quot;, &quot;unenthused&quot;, et cetera, and I&#x27;d say that&#x27;s accurate for her entire discograhy. Sorry, I don&#x27;t want to feel hopeless? &quot;Lost Boys&quot; is a good track though.</p>
        <p class="review"><strong>Favorite Song: </strong>Lost Boys</p>
        <a class="listen" href="https://www.youtube.com/watch?v=4KXnboPN1p4">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ_xbZGfs-QxVoiczVU8a_3DmSyPMF_fckV_6oF2UqhgQ&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Hakushi Hasegawa</p>
            <h2 class="title">Honest Feeling Album</h2>
          </div>
          <p class="rank"><span>#</span>64</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Experimental Jazz</li>
          <li>Japan</li>
          <li>Japanese</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Is it easier to see the rhythm than before?</p>
        <p class="review">Amazing, but lacks single power. Still worth checking out even if I&#x27;d suggest their previous albums over this one.</p>
        <p class="review"><strong>Favorite Song: </strong>Boss-Moire-FS</p>
        <a class="listen" href="https://www.youtube.com/watch?v=3fsNSkKvsCY&amp;pp=ygUVYm9zcy1tb2lyZS1mcyBoYWt1c2hp">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS6IFJBwvA9CNOk2MyKezU9MgLqZLKW2PAM7AbqGN21Mg&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Killowen</p>
            <h2 class="title">Addicted to Nostalgia</h2>
          </div>
          <p class="rank"><span>#</span>63</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Grime</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Aye, addicted to this nostalgia
  I&#x27;m lost inside my camera</p>
        <p class="review">A random but strikingly narrative driven project from this UK rapper. Draws on a very focused theme of Nostalgia, and he pulls it off despite being nostalgic for a time when he wasn&#x27;t famous, while remaining not famous. Perhaps that&#x27;s an all too surface level or literal reading of it, but I still give it praise.</p>
        <p class="review"><strong>Favorite Song: </strong>What&#x27;s Next</p>
        <a class="listen" href="https://www.youtube.com/watch?v=6zQxM8qfvkQ">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/6a5662b4e6d2f11cb5750ed8/1:1/w_450%2Cc_limit/26UMGIM39397.rgb%2520(1).jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Nia Archives</p>
            <h2 class="title">Emotional Junglist</h2>
          </div>
          <p class="rank"><span>#</span>62</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Pop DnB</li>
          <li>Australia</li>
          <li>English</li>
          <li>Album</li>
          <li>Is like... Jorja Smith</li>
        </ul>
        <p class="lyric">Giving me a run for my money
  Drip, drip, drip, drip, sticky like honey</p>
        <p class="review">Has more than a few standout moments, but as a whole, the album didn&#x27;t do it for me. If you were to listen to individual songs, you&#x27;d have a good time. Upon reexamnination, I realized that the reason the whole album felt like such a slog by the end was because it uses the same drums on nearly ever song.</p>
        <p class="review"><strong>Favorite Song: </strong>Train of Thought</p>
        <a class="listen" href="https://www.youtube.com/watch?v=nUScHKA8MF8">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTy4LrJt5m-QEPo-y4egFv6XYjqTZjDhPE8EQxia0_peg&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Baby Keem</p>
            <h2 class="title">Ca$ino</h2>
          </div>
          <p class="rank"><span>#</span>61</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Rap</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">There&#x27;s more than one way you should love me,
  I need you findin&#x27; that explosion</p>
        <p class="review">A very welcome diversion from what I typically think of the &quot;Baby Keem Sound&quot;.</p>
        <p class="review"><strong>Favorite Song: </strong>Dramatic Girl</p>
        <a class="listen" href="https://www.youtube.com/watch?v=tPf0-V6Poek">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a2367362865_16.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Jasmine Myra</p>
            <h2 class="title">Where Light Settles</h2>
          </div>
          <p class="rank"><span>#</span>60</p>
        </header>
        <ul class="pills">
          <li>Jazz</li>
          <li>UK</li>
          <li>N/A</li>
          <li>Album</li>
        </ul>
        <p class="lyric">[Instrumental]</p>
        <p class="review">It&#x27;s jazz. Not my favorite amongst her discography, but a worthy addition to it.</p>
        <p class="review"><strong>Favorite Song: </strong>Where Light Settles</p>
        <a class="listen" href="https://www.youtube.com/watch?v=8sfS_1zzeaA">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://upload.wikimedia.org/wikipedia/en/5/56/Gretta_Ray_-_Heartsong.jpg?utm_source=en.wikipedia.org&amp;utm_campaign=index&amp;utm_content=original" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Gretta Ray</p>
            <h2 class="title">Heartsong</h2>
          </div>
          <p class="rank"><span>#</span>59</p>
        </header>
        <ul class="pills">
          <li>Singer Songwriter</li>
          <li>Acoustic Indie</li>
          <li>Australia</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Could you pick anothеr song to play so I don’t cry?</p>
        <p class="review">It&#x27;s sweet. Not as good as her cover of &quot;Ipod Touch&quot; she recently did for tripleJ.</p>
        <p class="review"><strong>Favorite Song: </strong>Turn off my Music</p>
        <a class="listen" href="https://www.youtube.com/watch?v=yb5lhg7i1Io">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a4062823859_16.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Jess Williamson</p>
            <h2 class="title">A Mile South of Heaven</h2>
          </div>
          <p class="rank"><span>#</span>58</p>
        </header>
        <ul class="pills">
          <li>Country</li>
          <li>California Country</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Deep in the woods I feel the hum of the city
  It&#x27;s my birthday I want to feel pretty</p>
        <p class="review">Jess&#x27;s last album &quot;Time Aint Accidental&quot; was a real lightning in a bottle moment for me, so this was up there with Fontaines D.C. for my most anticipated album of the year. 
  It&#x27;s fine. Doesn&#x27;t hit as much or have as many standout tracks as her last two records, but far from an unpleasant or unmemorable experience. She&#x27;s just so lovely.</p>
        <p class="review"><strong>Favorite Song: </strong></p>
        <a class="listen" href="https://www.youtube.com/watch?v=bmu2JzQWEvk">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTwEaSkcbfkUPYLQRYkRbpsRq_fMzMrx2Tzlp74kkiIfg&amp;s=10" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">J. Cole</p>
            <h2 class="title">The Fall Off</h2>
          </div>
          <p class="rank"><span>#</span>57</p>
        </header>
        <ul class="pills">
          <li>HipHop</li>
          <li>Rap</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">26 was the blueprint, yeah, it made me 
  Old dog with some new tricks, atta baby</p>
        <p class="review">A mild gamble and a huge undertaking that pays off. 
  I liked J. Cole back in the day, but didn&#x27;t listen to him much post 2018&#x27;s K.O.D., and for me, his legacy was slightly, but notably damaged by his embarrasing Kendrick diss during 2024&#x27;s A list rap beef of which he went as far as to remove from his catalog and apologize for. So if you told me that a nearly TWO HOUR long J. Cole album would turn out not only good, but great, I wouldn&#x27;t believe you. 
  The marketting around this album has been strange. His first solid project since the now deleted &quot;Might Delete Later&quot; mixtape in 2024, Cole made it clear it would be his last. In doing so, he set a high bar for himself that I can&#x27;t believe he met. However, at the end of the day it&#x27;s still a J Cole album, filled with heady bars and 90s throwbacks. It doesn&#x27;t feel very fresh. Furthermore, while I enjoyed the first listen a lot, I didn&#x27;t feel obligated to listen to it in full again. 
  Overall, much of my praise is probably associated with my surprise that this wasn&#x27;t boring. Though if this truly is his last album, it&#x27;s not a bad one go to out on.</p>
        <p class="review"><strong>Favorite Song: </strong>Bunce Road Blues</p>
        <a class="listen" href="https://www.youtube.com/watch?v=BQdmfuMKqvs">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a0559639677_16.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Portraits of Tracy</p>
            <h2 class="title">Q: From Where Do Our Primal Instincts Originate? A: MTV!</h2>
          </div>
          <p class="rank"><span>#</span>56</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>EP</li>
        </ul>
        <p class="lyric">And before I knew time was due, I was in the jam</p>
        <p class="review">In 2024 I said that Tracy was going to blow up, and here we are. Granted, it&#x27;s in large parts thanks to excellent, well above par EP compared to her already fantastic debut album, but I&#x27;ll still take my credit for calling it.</p>
        <p class="review"><strong>Favorite Song: </strong></p>
        <a class="listen" href="https://www.youtube.com/watch?v=gufIZw4O2Po">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://thumb.wikimedia.org/wikipedia/en/thumb/8/82/Yves_Nail_Digital_Cover.webp/250px-Yves_Nail_Digital_Cover.webp?utm_source=en.wikipedia.org&amp;utm_campaign=parser&amp;utm_content=thumbnail" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Yves</p>
            <h2 class="title">Nail</h2>
          </div>
          <p class="rank"><span>#</span>55</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>Kpop</li>
          <li>South Korea</li>
          <li>Korean</li>
          <li>EP</li>
        </ul>
        <p class="lyric">Break it, break it and make it up.
  Don&#x27;t look away while I break myself in two</p>
        <p class="review">Actually adventurous Kpop?</p>
        <p class="review"><strong>Favorite Song: </strong>Break</p>
        <a class="listen" href="https://www.youtube.com/watch?v=04l_GY_v5Wk">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://media.pitchfork.com/photos/69f10711e942b25277d6bd6e/1:1/w_450%2Cc_limit/Noah%2520Kahan%2520The%2520Great%2520Divide.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Noah Kahan</p>
            <h2 class="title">The Great Divide</h2>
          </div>
          <p class="rank"><span>#</span>54</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Folk Rock</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">But at least I got a soul still, even if I&#x27;m in a bad placе
  Even if I&#x27;m eatin&#x27; fast food, sleepin&#x27; at my dad&#x27;s place</p>
        <p class="review">Bit too bloated and close to home for my tastes, but nothing to get upset about. I get the hype.&quot;Haircut&quot; hits for me.</p>
        <p class="review"><strong>Favorite Song: </strong>Haircut</p>
        <a class="listen" href="https://www.youtube.com/watch?v=h6rZf-AvLoY">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://f4.bcbits.com/img/a2846043416_10.jpg" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Mitski</p>
            <h2 class="title">Nothing&#x27;s About to Happen to Me</h2>
          </div>
          <p class="rank"><span>#</span>53</p>
        </header>
        <ul class="pills">
          <li>Pop</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">If you don&#x27;t like me now
  I will change for you</p>
        <p class="review">I listened to this album while walking on ice up to Foster and Emily&#x27;s house to feed their cats (fittingly), and the constant slipping an falling in front of passing cars really hurt my initial impression of the album. Even despite that, a few tracks stayed in rotation, and the album as a whole has grown on me over the course of the year.</p>
        <p class="review"><strong>Favorite Song: </strong>I&#x27;ll Change for You</p>
        <a class="listen" href="https://www.youtube.com/watch?v=BPy1NIiKKW0">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://i0.wp.com/highwayqueens.com/wp-content/uploads/2026/04/img_0512.jpg?fit=1200%2C1200&amp;ssl=1" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Ella Langley</p>
            <h2 class="title">Dandelion</h2>
          </div>
          <p class="rank"><span>#</span>52</p>
        </header>
        <ul class="pills">
          <li>Country</li>
          <li>USA</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Just when I thought I got him to fall in love with Tennessee</p>
        <p class="review">My honest take about Ella Langley is that Choosin Texas is an inoffensive, generational crossover bop and she deserves the success despite being kind of dumb. The whole album is good. Not an ounce of novelty can be found, but it held my attention a lot more than some other country records I heard this year, and does so while being a long ass album on top of it.</p>
        <p class="review"><strong>Favorite Song: </strong>Choosin Texas</p>
        <a class="listen" href="https://www.youtube.com/watch?v=hLOheGDwD_0&amp;pp=ygUcY2hvb3NpbmcgdGV4YXMgZWxsYSBsYW5nbGV5INIHCQmoCAGHKiGM7w%3D%3D">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
  <article class="album">
    <div class="card">
      <img class="cover" src="https://jjerome87.com/cdn/shop/files/9341004147034_Cover.jpg?v=1782405160" alt="album cover">
      <div class="info">
        <header class="head">
          <div>
            <p class="band">Jjerome87</p>
            <h2 class="title">The Canyon</h2>
          </div>
          <p class="rank"><span>#</span>51</p>
        </header>
        <ul class="pills">
          <li>Rock</li>
          <li>Alt Rock</li>
          <li>UK</li>
          <li>English</li>
          <li>Album</li>
        </ul>
        <p class="lyric">Turn this ocean liner around, towards the sun
  Full steam ahead to the ramp that took me months to build and set up</p>
        <p class="review">If you know the song &quot;Left Hand Free&quot; by Alt J, this is like the album version of that song. While it&#x27;s probably my least favorite Alt J song, it is somehow their most popular, and fleshing out the faux-western americana sound into a full album gave it enough room to breath.</p>
        <p class="review"><strong>Favorite Song: </strong>Brush me Like a Horse</p>
        <a class="listen" href="https://www.youtube.com/watch?v=cI6tjXBkf6c">
          <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
          Listen
        </a>
      </div>
    </div>
  </article>
</div>
<!--UPPER 50-->
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSc3dnrhspqZE1BSqaRKlgDK15EkK7F3lVlv-pwTejUjUzXKYh_NWzfrD8&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Faye Wong</p>
          <h2 class="title">Named Faye Wong</h2>
        </div>
        <p class="rank"><span>#</span>50</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Soft Pop</li>
        <li>China</li>
        <li>Mandarin</li>
        <li>Album</li>
      </ul>
      <p class="lyric">The wind blows over the face on a strange shore.
Think about being familiar.</p>
      <p class="review">我喜欢王菲。</p>
      <p class="review"><strong>Favorite Song: </strong>嘿</p>
      <a class="listen" href="https://www.youtube.com/watch?v=D8CeHaMG1X0&amp;pp=ygUO5Zi_ICBmYXllIHdvbmc%3D">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQRjDFC1Jd-o-v7zyL0Flzvm9zo6zPM_UVrDhldEJIBWQ&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Ecco2k</p>
          <h2 class="title">Echo</h2>
        </div>
        <p class="rank"><span>#</span>49</p>
      </header>
      <ul class="pills">
        <li>Electronic</li>
        <li>Cloud Pop</li>
        <li>Sweden</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I know it hurts your heart
But if it wasn&#x27;t strong would it beat so hard?</p>
      <p class="review">Kinda wanted it to be more but it&#x27;s still very well above par while also taking some artistic risks that make it distinct in his discography.</p>
      <p class="review"><strong>Favorite Song: </strong>French Exit</p>
      <a class="listen" href="https://www.youtube.com/watch?v=25A5Y0_qHCc">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQRzHcXUux4w6w4Pg9UmDHb-obZYDQl1TXjlo9m-3rwYgamyatAyO0_zMg&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Say Now</p>
          <h2 class="title">Say What You See</h2>
        </div>
        <p class="rank"><span>#</span>48</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Dance Pop</li>
        <li>UK</li>
        <li>English</li>
        <li>EP</li>
        <li>Is like... Blusher</li>
      </ul>
      <p class="lyric">They don&#x27;t know that I met my match</p>
      <p class="review">Don&#x27;t let the D-com aesthetics mislead you; this is some of the highest quality pop from a Western girl group I&#x27;ve heard in years. This is the point in the list where entire projects start getting good.</p>
      <p class="review"><strong>Favorite Song: </strong>Hot &amp; Talking</p>
      <a class="listen" href="https://www.youtube.com/watch?v=qDf7G83rcH8">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTXRZIDJkB3-rNxyU_VIuHSaBDIATOve-LhF43nCrDHtg&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Grace Ives</p>
          <h2 class="title">Girlfriend</h2>
        </div>
        <p class="rank"><span>#</span>47</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Alt Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Suck up, I&#x27;m a little bitch
All in, I&#x27;m an open house</p>
      <p class="review">This is an album that jumps around a lot in my rankings because it was actually pretty sonically distinct and memorable for me. That said, It lacks a clear narrative hook. Still a great soft pop album which calls me back to the peak of bedroom pop in the late 2010s.</p>
      <p class="review"><strong>Favorite Song: </strong>Trouble</p>
      <a class="listen" href="https://www.youtube.com/watch?v=4725lHevbBQ">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273557318ccf401251fe5efa334" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Frost Children</p>
          <h2 class="title">Tweaker Poem</h2>
        </div>
        <p class="rank"><span>#</span>46</p>
      </header>
      <ul class="pills">
        <li>Electronic</li>
        <li>Hyperpop</li>
        <li>USA</li>
        <li>English</li>
        <li>EP</li>
      </ul>
      <p class="lyric">Like satellites and we never get older
Next life, I&#x27;ma pull you way closer</p>
      <p class="review">Classic early-mid 2010s EDM. A welcome throwback without feeling pieced together or inauthentic.</p>
      <p class="review"><strong>Favorite Song: </strong>Afterlife</p>
      <a class="listen" href="https://www.youtube.com/watch?v=AEEesEP14a0">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRa75Zc-JkyEH2JILprMCHkzEeuX-aQPhN0yGMW3HkyxdBtGVClIjfHpDal&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Carly Ray Jepsen</p>
          <h2 class="title">Day and Night</h2>
        </div>
        <p class="rank"><span>#</span>45</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Pop</li>
        <li>Canada</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Hold me to the light
I believe the words you say, you can&#x27;t change my mind</p>
      <p class="review">Corny as hell on occasion but somehow one of my most listened to albums of 2026.</p>
      <p class="review"><strong>Favorite Song: </strong>Hold Me to the Light</p>
      <a class="listen" href="https://www.youtube.com/watch?v=QOOt_37_fHI&amp;pp=ygUlaG9sZCBtZSB0byB0aGUgbGlnaHQgY2FybHkgcmFlIGplcHNlbg%3D%3D">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR6sAIV9BYGP9N19QtmeejCxEbdE0FRMkHvnAQRdnql8w&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Gus Dapperton</p>
          <h2 class="title">4 Dear Life</h2>
        </div>
        <p class="rank"><span>#</span>44</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Indie Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I don&#x27;t wanna talk, wanna sing, wanna speak to you
Take me in the back and show me just how much I mean to you</p>
      <p class="review">Despite not listening to his last album, I&#x27;ve been a fan of Gus since his first release in 2016, and it&#x27;s been cool to see his evolution from bedroom indie pop to whatever this is. In short, this album has some banger moments and more than enough variety in the tracklist to keep you awake and entertained. Great features too.</p>
      <p class="review"><strong>Favorite Song: </strong>Sweet Tooth</p>
      <a class="listen" href="https://www.youtube.com/watch?v=Dgp5lsfCm3c">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://media.pitchfork.com/photos/6a27c8421afda97beb764c5f/1:1/w_450%2Cc_limit/KatzPascale%2520-%2520Elegy.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">KatzPascale</p>
          <h2 class="title">Elegy</h2>
        </div>
        <p class="rank"><span>#</span>43</p>
      </header>
      <ul class="pills">
        <li>Jazz</li>
        <li>Ethereal Ambient</li>
        <li>USA</li>
        <li>English</li>
        <li>EP</li>
      </ul>
      <p class="lyric">Waste your time, I take my time
Spending time, To kill your time</p>
      <p class="review">Really beautiful EP from some hometown heroes.</p>
      <p class="review"><strong>Favorite Song: </strong>GBTC</p>
      <a class="listen" href="https://www.youtube.com/watch?v=UhMoDzUuqX0">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTf7TjMEnv59rnIy91Liy2f6uV13J7L9ZBjOS2ETwj1_uUaGi5NRdaIenI&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Rachel Chinouriri</p>
          <h2 class="title">I Think I Spoke Too Soon</h2>
        </div>
        <p class="rank"><span>#</span>42</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Indie Pop</li>
        <li>UK</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Still don&#x27;t know her name
Dancing is her weakness, weakness I adore</p>
      <p class="review">Fresh and also somehow classic pop. Very &quot;back to roots&quot; while also sounding new. For that same reason, I unfortunately don&#x27;t give the album the credit it deserves when thinking back on it. It takes risks, it&#x27;s catchy as hell, and there are little to no bland moments on it. Perhaps it just needs a bit stronger of a narrative hook. Regardless, banger album.</p>
      <p class="review"><strong>Favorite Song: </strong>Make Believe</p>
      <a class="listen" href="https://www.youtube.com/watch?v=Nzs4qswccqM">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://upload.wikimedia.org/wikipedia/en/a/a6/Jill_Scott_To_Whom_It_May_Concern.jpeg?utm_source=en.wikipedia.org&amp;utm_campaign=index&amp;utm_content=original" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Jill Scott</p>
          <h2 class="title">To Whom This May Concern</h2>
        </div>
        <p class="rank"><span>#</span>41</p>
      </header>
      <ul class="pills">
        <li>R&amp;B</li>
        <li>Neo Soul</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">So much pressure to appear
Just like them</p>
      <p class="review">Good raps.</p>
      <p class="review"><strong>Favorite Song: </strong>Pressha</p>
      <a class="listen" href="https://www.youtube.com/watch?v=Wr0e0zCwUB0">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a0129665922_2.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Eartheater</p>
          <h2 class="title">Heavenly Body: If I&#x27;m the Bottle, You&#x27;re The Message</h2>
        </div>
        <p class="rank"><span>#</span>40</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Ethereal Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Doctor said he&#x27;s gonna have to cut me open</p>
      <p class="review">Award for the best album title of the year. 
Childbirth was scary enough to me. Eartheater&#x27;s depiction of it and what pregnancy does to one&#x27;s psyche made it a whole lot worse. Insane album that I want to stay far away from in the future. Nightmarish in the nicest way possible.</p>
      <p class="review"><strong>Favorite Song: </strong>Hers Before Hers</p>
      <a class="listen" href="https://www.youtube.com/watch?v=5iMcoyKzaEg">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a0062762470_16.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Bricknasty</p>
          <h2 class="title">Forever</h2>
        </div>
        <p class="rank"><span>#</span>39</p>
      </header>
      <ul class="pills">
        <li>Genre: ?</li>
        <li>Subgenre: ?</li>
        <li>Ireland</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I used to feel it burn, it used to seem absurd
The hate inside yourself, I loved the pain I heard</p>
      <p class="review">I like these guys. They&#x27;re somehow always able to inject a ton of swing into their music in a way that a lot of other small artists are unable to.</p>
      <p class="review"><strong>Favorite Song: </strong>Bobinov</p>
      <a class="listen" href="https://www.youtube.com/watch?v=nHO_vdDKAgY">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27309353130c85381670bfaa681" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Florence Road</p>
          <h2 class="title">Spring Forward</h2>
        </div>
        <p class="rank"><span>#</span>38</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Rock</li>
        <li>Ireland</li>
        <li>English</li>
        <li>EP</li>
      </ul>
      <p class="lyric">Storm warnings, were they always there?
I guess I didn&#x27;t care</p>
      <p class="review">Maybe my favorite band rn. Their first album is going to hit like crack.</p>
      <p class="review"><strong>Favorite Song: </strong>Storm Warnings</p>
      <a class="listen" href="https://www.youtube.com/watch?v=UCyqeQVm2vc&amp;pp=ygUNZmxvcmVuY2Ugcm9hZNIHCQmoCAGHKiGM7w%3D%3D">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b2739370c420f5dcc2711ca6a41f" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Sarah Kinsley</p>
          <h2 class="title">Fleeting</h2>
        </div>
        <p class="rank"><span>#</span>37</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Synthpop</li>
        <li>USA</li>
        <li>English</li>
        <li>EP</li>
      </ul>
      <p class="lyric">Love is not enough after all
Love is just a man I used to call</p>
      <p class="review">I loved her 2024 album and this feels like a welcome, more refined, and more mature addition to it.</p>
      <p class="review"><strong>Favorite Song: </strong>After All</p>
      <a class="listen" href="https://www.youtube.com/watch?v=9uMUSOxwy2A&amp;pp=ygUXc2FyYWgga2luc2xleSBhZnRlciBhbGw%3D">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://media.pitchfork.com/photos/699618caedae7ae52c5af08d/1:1/w_450%2Cc_limit/Charli%2520XCX%2520Wuthering%2520Heights.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Charli XCX</p>
          <h2 class="title">Wuthering Heights</h2>
        </div>
        <p class="rank"><span>#</span>36</p>
      </header>
      <ul class="pills">
        <li>Electronic</li>
        <li>Ethereal Pop</li>
        <li>UK</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">You&#x27;re always my reminder
I&#x27;ll never prove you wrong</p>
      <p class="review">Shocker - sarcastically since it&#x27;s Charli XCX but also not because this was FOR A MOVIE.</p>
      <p class="review"><strong>Favorite Song: </strong>Chains of Love</p>
      <a class="listen" href="https://www.youtube.com/watch?v=tG1HKY6Jwas">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSxGs66J-_TmLLEM8KkQ8P12nCqGaZxPg5oFSbaKZClL3m_by6_8WHXZjs&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Babehoven</p>
          <h2 class="title">I see them, I see me</h2>
        </div>
        <p class="rank"><span>#</span>35</p>
      </header>
      <ul class="pills">
        <li>Folk</li>
        <li>Americana</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I’ve been walking in the woods, and I see someone new</p>
      <p class="review">Really great little folk record, though slows down quite a bit towards the end with a more depressive tone.</p>
      <p class="review"><strong>Favorite Song: </strong>Monster</p>
      <a class="listen" href="https://www.youtube.com/watch?v=5cBspC3VQ-8">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTFWboEHztIy5tIbjLdpHzmVqT5ukOH83ujo8soK_dr2Q&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Friends&amp;</p>
          <h2 class="title">Folx</h2>
        </div>
        <p class="rank"><span>#</span>34</p>
      </header>
      <ul class="pills">
        <li>Collage</li>
        <li>Glitchpop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... 100 Gecs, Katamari Damacy</li>
      </ul>
      <p class="lyric">Pass out under the lamp, change plans
Finish free drinks concisely, concisely, concisely, concisely</p>
      <p class="review">I&#x27;m pretty sure whoever made this album took 5 years to do it and also belongs in an insane asylum.</p>
      <p class="review"><strong>Favorite Song: </strong>Amazing Grace // genie with alcohol addiction abets to collaborate @ the campaign fundraiser .. Falling Madly in Love</p>
      <a class="listen" href="https://www.youtube.com/watch?v=tP8uuVDU9_g">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://media.pitchfork.com/photos/699602734332cd1e9d52fb64/master/pass/american-football-lp4.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">American Football</p>
          <h2 class="title">American Football 4</h2>
        </div>
        <p class="rank"><span>#</span>33</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Midwest Emo</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I found every vein in the dark, I hid my shame in the dark,
I got turned on in the dark, I was so far gone in the dark</p>
      <p class="review">The drums go crazy.</p>
      <p class="review"><strong>Favorite Song: </strong>Bad Moons</p>
      <a class="listen" href="https://www.youtube.com/watch?v=iQYXy_czQVg">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a2264495828_10.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Angine de Poitrine</p>
          <h2 class="title">Vol.II</h2>
        </div>
        <p class="rank"><span>#</span>32</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Math Rock</li>
        <li>Canada</li>
        <li>N/A</li>
        <li>Album</li>
      </ul>
      <p class="lyric">N/A</p>
      <p class="review">&quot;German idea of a joke: what if the prog rock band which plays very difficult music we have one playing triangle which is not so difficult&quot;&lt;br&gt; That tweet doesn&#x27;t have much to do with the record but I can&#x27;t help but bring it up anytime I think of this album. Shit&#x27;s crazy intriguing.</p>
      <p class="review"><strong>Favorite Song: </strong>Fabienk</p>
      <a class="listen" href="https://www.youtube.com/watch?v=pRgHYWOtqqc">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a0908375874_16.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Lip Critic</p>
          <h2 class="title">Theft World</h2>
        </div>
        <p class="rank"><span>#</span>31</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Industrial Punk</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">And does it really mattеr when things come unglued?
Something falls apart holding on to you</p>
      <p class="review">Very visceral industrial rock record (though it bends genre quit frequently). Very exciting and innovative, while managing to directly convey a message without getting too in your face about it.</p>
      <p class="review"><strong>Favorite Song: </strong>Legs In a Snare</p>
      <a class="listen" href="https://www.youtube.com/watch?v=kTaK6uz-SWU">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://media.pitchfork.com/photos/6ad8c722307e18bf9f5d1583/master/pass/bassvictim-peace-war-album-art.jpeg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Bassvictim</p>
          <h2 class="title">Peace and War</h2>
        </div>
        <p class="rank"><span>#</span>30</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Sleazepop</li>
        <li>UK</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">You fucking fucked me</p>
      <p class="review">This duo consists of a couple of brats who went on the record saying that they hated this album after I already decided that I loved it. Fuck you guys, it&#x27;s good. Granted, it&#x27;s the only album of theirs I&#x27;ve listened to out of their many releases for being relatively new artists, but I am only human.</p>
      <p class="review"><strong>Favorite Song: </strong>7</p>
      <a class="listen" href="https://www.youtube.com/watch?v=xFGPVq_2cRI">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://thrillhouserecords.com/cdn/shop/files/olivia-rodrigo_you-seem.webp?v=1783206444" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Olivia Rodrigo</p>
          <h2 class="title">you seem pretty sad for a girl so in love</h2>
        </div>
        <p class="rank"><span>#</span>29</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Doom Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I&#x27;m a sad shell of a woman and I&#x27;ve got maggots for brains</p>
      <p class="review">Somewhat showtuney in a way but undeniably great in most aspects. In reality this deserves to be higher but I&#x27;m knowingly taking Olivia for granted. I&#x27;ll state now that I appreciate an S-Lister being vulnerable, creative, and adventrous as her despite her fame It&#x27;s very fitting that she collaborates with Chappel Roan on that front. My only complaint is that I wish she would divert from the sad girl schtick more. My favorite song by her, and my most played song of 2023 is &quot;Ballad of a Homeschool Girl&quot;, which is anything but a Ballad. Plug in the guitar more lady.</p>
      <p class="review"><strong>Favorite Song: </strong>Maggots for Brains</p>
      <a class="listen" href="https://www.youtube.com/watch?v=lwiQSOaI_XE">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRkREvHmlTGLsKBxJ3mqagK_uIpVE675GPBoNi2sFFzzMNwhDGinQUBsQCK&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Dru Kelly</p>
          <h2 class="title">Sum Breakup Songs</h2>
        </div>
        <p class="rank"><span>#</span>28</p>
      </header>
      <ul class="pills">
        <li>HipHop</li>
        <li>Rap</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Take your bitch ass home because bitch I&#x27;m grown,
nobody in your life tell you the shit that I&#x27;m on</p>
      <p class="review">Would also highly recommend his single &quot;Pocket Book&quot;. One of the funniest and grooviest songs I&#x27;ve heard this year.</p>
      <p class="review"><strong>Favorite Song: </strong>Peachy</p>
      <a class="listen" href="https://www.youtube.com/watch?v=GhOnYdwK-6Q">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://media.pitchfork.com/photos/6a7f252f84348e8cbb2b41ac/1:1/w_320,c_limit/Troye%20Sivan%20She&#x27;s%20the%20Best.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Troye Sivan</p>
          <h2 class="title">She&#x27;s the Best</h2>
        </div>
        <p class="rank"><span>#</span>27</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Dance Pop</li>
        <li>Australia</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Fucking forever</p>
      <p class="review">A lot artsy-er than his last album for better and for worse, but more than enough fantastically unique and creative moments to keep you attentive and satisfied.</p>
      <p class="review"><strong>Favorite Song: </strong>I Do This For You</p>
      <a class="listen" href="https://www.youtube.com/watch?v=mFA1P8ZzoLw">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a3307502872_16.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Angela Autumn</p>
          <h2 class="title">Believer</h2>
        </div>
        <p class="rank"><span>#</span>26</p>
      </header>
      <ul class="pills">
        <li>Folk</li>
        <li>Appalachia</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">If billionaires loved homeless youth like I was lovin&#x27; you,
then everyone in this room would be swimmin in sweet perfume</p>
      <p class="review">What a voice.</p>
      <p class="review"><strong>Favorite Song: </strong>Millionaire Money</p>
      <a class="listen" href="https://www.youtube.com/watch?v=g6sXxOHSMo8">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://static.qobuz.com/images/covers/iv/j3/qazug7h5vj3iv_600.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Sophia Stel</p>
          <h2 class="title">The Greatest Album of All Time</h2>
        </div>
        <p class="rank"><span>#</span>25</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Trip Hop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Charli XCX, Audrey Hobert</li>
      </ul>
      <p class="lyric">My money, my wrist, my watch, my party, my house, my everything
I&#x27;ll never run out I&#x27;ll walk, just watch.</p>
      <p class="review">Not the greatest album of all time, but still pretty great.</p>
      <p class="review"><strong>Favorite Song: </strong>I&#x27;ll Walk</p>
      <a class="listen" href="https://www.youtube.com/watch?v=umjetoJwKy8">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT91hzfLNYx9b5srRtixH5bmymXVySqN6dc-Nj79uZXn0U308rzqO-wKygn&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Fontaines DC</p>
          <h2 class="title">Dopamine Chamber</h2>
        </div>
        <p class="rank"><span>#</span>24</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Post Punk</li>
        <li>Ireland</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">More abuse than an Adderall
Shit, I&#x27;m sorry, didn&#x27;t realise I called</p>
      <p class="review">Solid, and more importantly, a distinct follow up to their killer 2024 record, yet much darker and less of an easy listen then I would have liked.</p>
      <p class="review"><strong>Favorite Song: </strong>Tongue</p>
      <a class="listen" href="https://www.youtube.com/watch?v=5OsIwKHppho&amp;pp=ygUTdG9uZ3VlIGZvbnRhaW5lcyBkY9IHCQmoCAGHKiGM7w%3D%3D">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQL17odXpVkfRkgBu0wHsFtRwjYRu1iyKkScaakaXl_kFbByh8lrMqJJCOT&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Fcukers</p>
          <h2 class="title">Ö</h2>
        </div>
        <p class="rank"><span>#</span>23</p>
      </header>
      <ul class="pills">
        <li>Electronic</li>
        <li>House</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Rock rock rock rock rock rock rock rock</p>
      <p class="review">Generational house party music.</p>
      <p class="review"><strong>Favorite Song: </strong>Lonely</p>
      <a class="listen" href="https://www.youtube.com/watch?v=oZLhC8Jja_o">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27397c0928704e5a2bd8d4c5b90" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Raye</p>
          <h2 class="title">This Album May Contain Hope</h2>
        </div>
        <p class="rank"><span>#</span>22</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Pop Soul</li>
        <li>UK</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Rosalia</li>
      </ul>
      <p class="lyric">Find a little faith to hold on my friend, 
there will be happier times ahead</p>
      <p class="review">Audatious, ambitious, cinematic, funny, poignant - even despite one too many nudge-nudge wink-wink moments, I can&#x27;t help but loving the first listen. This is the kind of album I stand no chance against.</p>
      <p class="review"><strong>Favorite Song: </strong>Click Clack Symphony</p>
      <a class="listen" href="https://www.youtube.com/watch?v=HtVcltkn3HI">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQXAeK08F6sVNrMOolIluXDxyCOldCPFol-RburOUgEd1YuSjIe3gCb2xHM&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Katie Tupper</p>
          <h2 class="title">Greyound</h2>
        </div>
        <p class="rank"><span>#</span>21</p>
      </header>
      <ul class="pills">
        <li>R&amp;B</li>
        <li>Pop Soul</li>
        <li>Canada</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Tennessee heat got me under a spell
Lie like a dog, but you treat me so well</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>Obviously Desperate</p>
      <a class="listen" href="https://www.youtube.com/watch?v=glpqQOhDA14">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://136253395.cdn6.editmysite.com/uploads/1/3/6/2/136253395/SD4ZK7IY4ZMECFJBEFBPO34Z.jpeg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Adela</p>
          <h2 class="title">Prima</h2>
        </div>
        <p class="rank"><span>#</span>20</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Dance Pop</li>
        <li>Slovakia</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Mm-mm-mm, his face is so androgynous
We kinda look alike</p>
      <p class="review">This chick almost got stuck with Katseye?</p>
      <p class="review"><strong>Favorite Song: </strong>Nicole Kidman</p>
      <a class="listen" href="https://www.youtube.com/watch?v=nAkgh2DDqh4">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTsHPmtqwaUvZqPAfRVIgnfqOaTFjtGV__yQxFrOsICNQ&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">By Storm (Injury Reserve)</p>
          <h2 class="title">My Ghosts Go Ghost</h2>
        </div>
        <p class="rank"><span>#</span>19</p>
      </header>
      <ul class="pills">
        <li>HipHop</li>
        <li>Experimental Rap</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Injury Reserve</li>
      </ul>
      <p class="lyric">My ghosts go (My ghosts go), ghost 
No, there&#x27;s no knowing where he go</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>Can I Have You All to Myself?</p>
      <a class="listen" href="https://www.youtube.com/watch?v=pwKnB5CQg1k&amp;list=OLAK5uy_kav-UmIvRfUB0nlJdwltroIv2pLxAxNFc&amp;index=9">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a0329438630_10.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Beabadoobie</p>
          <h2 class="title">Pylon</h2>
        </div>
        <p class="rank"><span>#</span>18</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Alt Rock</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Clairo</li>
      </ul>
      <p class="lyric">At least we&#x27;re connected
like a pylon on an open road</p>
      <p class="review">A nice change of pace for Bea with a lot of great lyricisim throughout!</p>
      <p class="review"><strong>Favorite Song: </strong>Pylon</p>
      <a class="listen" href="https://www.youtube.com/channel/UCOf6pX571cKC0rhOZqv2y7Q">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a0214810286_10.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Protomartyr</p>
          <h2 class="title">Hotel Usona</h2>
        </div>
        <p class="rank"><span>#</span>17</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Post Punk</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">A third country arises in a dream
Where bullets are precious things only fit for the skulls of men who profit from this suffering</p>
      <p class="review">Another &quot;rock album depicting the end of the world&quot;, but distinct in its ability to infect the listener with such vivid imagery - both astonishingly beautiful and devastating.</p>
      <p class="review"><strong>Favorite Song: </strong>Sounds we Cannot Hear</p>
      <a class="listen" href="https://www.youtube.com/watch?v=hUmCPTQXWZI">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27396298f82f0a7f58e5639980e" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Ledbyher</p>
          <h2 class="title">The Elephant</h2>
        </div>
        <p class="rank"><span>#</span>16</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Grime</li>
        <li>UK</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">I&#x27;ma turn heads soon as they hear this,
so of course they&#x27;re gonna fucking hear this</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>Remember Remember</p>
      <a class="listen" href="https://www.youtube.com/watch?v=SbbNzmYGLws">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://thumb.wikimedia.org/wikipedia/en/thumb/0/0e/Music%2C_Fashion%2C_Film_by_Charli_XCX.jpeg/250px-Music%2C_Fashion%2C_Film_by_Charli_XCX.jpeg?utm_source=en.wikipedia.org&amp;utm_campaign=parser&amp;utm_content=thumbnail" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Charli XCX</p>
          <h2 class="title">Music, Fashion, Film</h2>
        </div>
        <p class="rank"><span>#</span>15</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Art Pop</li>
        <li>UK</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">They are dead, they are gone
noone last forever</p>
      <p class="review">A very fitting tweet I saw about this album is that Charlie made this to scare off the half of her fanbase who couldn&#x27;t hang.</p>
      <p class="review"><strong>Favorite Song: </strong>2007</p>
      <a class="listen" href="https://www.youtube.com/watch?v=VVCsNcHlgdQ">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a2623687861_10.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Aldous Harding</p>
          <h2 class="title">Train on the Island</h2>
        </div>
        <p class="rank"><span>#</span>14</p>
      </header>
      <ul class="pills">
        <li>Singer Songwriter</li>
        <li>Alternative Folk</li>
        <li>New Zealand</li>
        <li>Engish</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Men touched my leg, and I thought:
&quot;React just like a girl&quot;</p>
      <p class="review">Aldous Harding could cuss me out and all I&#x27;d hear is poetry.</p>
      <p class="review"><strong>Favorite Song: </strong>San Francisco</p>
      <a class="listen" href="https://www.youtube.com/watch?v=XwoaHxO5o10">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a1110514802_10.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Underscores</p>
          <h2 class="title">U</h2>
        </div>
        <p class="rank"><span>#</span>13</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Sleazepop / PC Music</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Jane Remover</li>
      </ul>
      <p class="lyric">And you think I&#x27;m so Hollywood?</p>
      <p class="review">I genuinely thought that with all the buzz around this artist that she was an industry plant. Nope! It&#x27;s just that good.</p>
      <p class="review"><strong>Favorite Song: </strong>Hollywood Forever</p>
      <a class="listen" href="https://www.youtube.com/watch?v=KPcTegUjiIM&amp;pp=ygUdaG9sbHl3b29kIGZvcmV2ZXIgdW5kZXJzY29yZXM%3D">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b2735932b2362d978f6fa10ca63e" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Yebba</p>
          <h2 class="title">Jean</h2>
        </div>
        <p class="rank"><span>#</span>12</p>
      </header>
      <ul class="pills">
        <li>R&amp;B</li>
        <li>Alt R&amp;B</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Tems</li>
      </ul>
      <p class="lyric">Maybe I could be your superhero, set it off in the end
Swinging from the edifice and landing in the palm of your hand</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>Delicate Roots</p>
      <a class="listen" href="https://www.youtube.com/watch?v=jCqmeSRT3xI">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273ebba7f94ec16f8f999097b74" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">No.006</p>
          <h2 class="title">003</h2>
        </div>
        <p class="rank"><span>#</span>11</p>
      </header>
      <ul class="pills">
        <li>Electronic</li>
        <li>Glitchpop</li>
        <li>China</li>
        <li>Mandarin</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Adrenaline, GB, Joy, Dry Cleaning
The Ten Commandments (Cyber ​​Brahma Version)</p>
      <p class="review"><img src="../../assets/img/memes/5gpuppy.jpg" alt="meme"></p>
      <p class="review"><strong>Favorite Song: </strong>ao3g.v3n.ai2h</p>
      <a class="listen" href="https://www.youtube.com/watch?v=GvBkdDg4Hys&amp;list=OLAK5uy_lGNxWneFfTHM5ZhNLpTUoidBp98oHiCWc&amp;index=5&amp;pp=8AUB">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b27370202a53753de37a79b85d4a" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Genesis Owusu</p>
          <h2 class="title">Redstar Wu &amp; The Worldwide Scourge</h2>
        </div>
        <p class="rank"><span>#</span>10</p>
      </header>
      <ul class="pills">
        <li>Other</li>
        <li>Dance Punk</li>
        <li>Australia</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Death Grips</li>
      </ul>
      <p class="lyric">Down right lunacy, down right lunacy
had a good time, what it do to me</p>
      <p class="review">“The history of all hitherto existing society is the history of class struggles. Freeman and slave, patrician and plebeian, lord and serf, guildmaster and journeyman, in a word, oppressor and oppressed, stood in constant opposition to one another, carried on an uninterrupted, now hidden, now open fight, that each time ended, either in the revolutionary reconstitution of society at large, or in the common ruin of the contending classes.”</p>
      <p class="review"><strong>Favorite Song: </strong>Life Keeps Going</p>
      <a class="listen" href="https://www.youtube.com/watch?v=gluT1ObPmQA">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTdvghg53i8IzAKlzBwO3MlJIprtk5xJJeagCS58ImemA&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Kaatayra</p>
          <h2 class="title">Caminhos de Aguas</h2>
        </div>
        <p class="rank"><span>#</span>9</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Folk Metal</li>
        <li>Brazil</li>
        <li>Portugese</li>
        <li>Album</li>
        <li>Is like... Deafheaven</li>
      </ul>
      <p class="lyric">I&#x27;m becoming a river.
A river without a name.</p>
      <p class="review">Not going to be everyone&#x27;s cup of tea but I found this record to be incredibly moving and creative. I heard they're a typical metal band that kept the instrumentation but swapped their instruments for those made in indigenous Amazonian communities, and each song was about experiences on various Rivers in Brazil. Don't quote me on that but it's completely believable to me. </p>
      <p class="review"><strong>Favorite Song: </strong>Caminhos De Agua</p>
      <a class="listen" href="https://www.youtube.com/watch?v=kjnJshd1B8A&amp;pp=ygUYa2FhdGF5cmFjYW1oaW5vcyBkZSBhZ3Vh">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://f4.bcbits.com/img/a1878873385_16.jpg" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Chat Pile</p>
          <h2 class="title">Who Loves the Sun</h2>
        </div>
        <p class="rank"><span>#</span>8</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Sludge Metal</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">Hard to think that you whole life can pass
As a series of acts of subordination.</p>
      <p class="review">Of all the albums to soundtrack the end of the world, this is the most moving one I listened to.</p>
      <p class="review"><strong>Favorite Song: </strong>PEN I S MALL</p>
      <a class="listen" href="https://www.youtube.com/watch?v=KbNjkexjl9E">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSF9om392Y0YtyoyJangDNQX1zOYPCn9szMbqWl5iIYm8_hQMiRfqXfrQ&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Remi Wolf</p>
          <h2 class="title">Mud</h2>
        </div>
        <p class="rank"><span>#</span>7</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Alt Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Rachel Chinouriri, Holly Humberstone</li>
      </ul>
      <p class="lyric">I&#x27;m never getting far with your tongue tied &#x27;round my neck</p>
      <p class="review">Remi wouldn&#x27;t be nearly as popular of an artist if not for fitting nicely into the covid-bedroom pop scene, like Benee, I feel it&#x27;s hard for those artists to break out of the association with &quot;lockdown&quot;. Furthermore, I&#x27;ve also seen her as someone who wasn&#x27;t 100% serious about making impactful music and being more of a &quot;just for fun&quot; artist. Turns out she is and has always been an absolute powerhouse.</p>
      <p class="review"><strong>Favorite Song: </strong>Champagne</p>
      <a class="listen" href="https://www.youtube.com/watch?v=dR8kuO9jt88">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSEZVS1nlLlnOFnXhZVsIGyIbmoqiQpgQcLv_l6VQOGOg&s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Tinashe</p>
          <h2 class="title">Popstar</h2>
        </div>
        <p class="rank"><span>#</span>6</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Dance Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Troye Sivan</li>
      </ul>
      <p class="lyric">Don&#x27;t fall in love with a popstar</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>Crash Out</p>
      <a class="listen" href="https://www.youtube.com/watch?v=w24EE2ns2UM">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSN6paFZrTvuWS8QIPfdN-07hrKwBo01PnNvHCyLsFfkw&amp;s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Slayyyter</p>
          <h2 class="title">Wor$t Girl in America</h2>
        </div>
        <p class="rank"><span>#</span>5</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Sleazepop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Charli XCX, Danny Brown</li>
      </ul>
      <p class="lyric">I kinda hate you but
It doesn&#x27;t matter, let me dance</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>Brittany Murphy</p>
      <a class="listen" href="https://www.youtube.com/watch?v=TZCE6PfaUWA">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273d3edfd84ef7407413495aeaf" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Annabelle Dinda</p>
          <h2 class="title">Some Things Never Leave</h2>
        </div>
        <p class="rank"><span>#</span>4</p>
      </header>
      <ul class="pills">
        <li>Singer Songwriter</li>
        <li>Folk Pop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... The Army, The Navy, Perfume Genius</li>
      </ul>
      <p class="lyric">When I start catastrophizing, I call you to stem the rising
Ache of living, fear of dying, &quot;they&#x27;re the same!&quot; says fate while sighing</p>
      <p class="review"></p>
      <p class="review"><strong>Favorite Song: </strong>The Hand</p>
      <a class="listen" href="https://www.youtube.com/watch?v=a2jGt3VMlcM">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://shop.rockhall.com/cdn/shop/files/brandon-flowers-thrasher.jpg?v=1787317429" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Brandon Flowers</p>
          <h2 class="title">Thrasher</h2>
        </div>
        <p class="rank"><span>#</span>3</p>
      </header>
      <ul class="pills">
        <li>Country</li>
        <li>Heartland Rock</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... Bruce Springsteen</li>
      </ul>
      <p class="lyric">Some fit the mold like a book on the shelf
Some are hardwired for something else</p>
      <p class="review">Never been much of a fan of The Killers but I gave this a chance and I&#x27;m glad I did. Sitting on the beach watching the sunset as the album closed with such a crescendo final track was such an experience. Beautifully heartfelt throughout.</p>
      <p class="review"><strong>Favorite Song: </strong>Angel</p>
      <a class="listen" href="https://www.youtube.com/watch?v=jqjaHOfjUPU&amp;pp=ygUVYW5nZWwgYnJhbmRvbiBmbG93ZXJz">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://i.scdn.co/image/ab67616d0000b273b5b273ebd1632a05019cd75c" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Tiffany Day</p>
          <h2 class="title">Halo</h2>
        </div>
        <p class="rank"><span>#</span>2</p>
      </header>
      <ul class="pills">
        <li>Pop</li>
        <li>Sleazepop</li>
        <li>USA</li>
        <li>English</li>
        <li>Album</li>
        <li>Is like... 2Hollis, Jane Remover, Ninajirachi, Daine</li>
      </ul>
      <p class="lyric">Because I&#x27;m all up in my head, I&#x27;m an American girl
I know I don&#x27;t look like you yet, wanna be part of your world</p>
      <p class="review">Doesn&#x27;t push the envelope much, yet is utterly perfect in what it tries to be while communicating so much self and story in a concise and focused package. Easily my most listened to album of the year.</p>
      <p class="review"><strong>Favorite Song: </strong>Look Up</p>
      <a class="listen" href="https://www.youtube.com/watch?v=72obZ2vApOE">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<article class="album">
  <div class="card">
    <img class="cover" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT1vyC2yKQnT97fWKQIS6IoGo4Llui_MlCu9E4SkqcMuA&s=10" alt="album cover">
    <div class="info">
      <header class="head">
        <div>
          <p class="band">Piss</p>
          <h2 class="title">You Made Me / Skin on Linen</h2>
        </div>
        <p class="rank"><span>#</span>1</p>
      </header>
      <ul class="pills">
        <li>Rock</li>
        <li>Noise Rock</li>
        <li>Canada</li>
        <li>English</li>
        <li>Album</li>
      </ul>
      <p class="lyric">As every act of violence against one woman creates an atmosphere of threat against all women, our actions contribute... to the development of an atmosphere of &quot;Resistance is possible&quot;</p>
      <p class="review">Heavy TW: This is an album about sexual violence and rape culture. &lt;br&gt;
Like last year, I tried originally tried to balance my subjective take on each album with objective review scores, taking into account nuance, narrative, novelty, listenability, tracklist diversity, et cetera. I cannot and will not  do that with with this project, and moreso, it may cause me to throw out that objective rating system all together. &lt;br&gt;
I have never in my life heard anything like this album. Every single element is drenched in dread, fury, and a desperate cry to be seen and heard. &lt;br&gt; Had I heard this earlier in the year I would have much more trouble ranking projects because of how fruitless it proved comparison is.</p>
      <p class="review"><strong>Favorite Song: </strong>Rote Zora &quot;Resistance is Possible&quot; interview, June 1984.</p>
      <a class="listen" href="https://www.youtube.com/watch?v=6TiFlIIijPA">
        <svg viewBox="0 0 10 12" aria-hidden="true"><path d="M0 0l10 6-10 6z" fill="currentColor"/></svg>
        Listen
      </a>
    </div>
  </div>
</article>
<!-- LIST ENDS HERE -->
<!--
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
</ul>-->
<br>


  <a href="https://www.dylanrhymaun.com/writing/fun/albumsof2025.html" target="_blank" style="text-decoration: underline;">Check out my top albums of 2025!</a><br>
  <a href="https://www.dylanrhymaun.com/writing/fun/albumsof2024.html" target="_blank" style="text-decoration: underline;">Or even my top albums of 2024!</a><br>
  <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ" target="_blank" style="text-decoration: underline;">or 2023?</a>
<img src="../../assets/img/memes/gamify.jpg" alt="Meme">

<script>
  const btn = document.getElementById("toggle-more");
  const more = document.getElementById("more");

  btn.addEventListener("click", () => {
    more.hidden = !more.hidden;
    btn.setAttribute("aria-expanded", String(!more.hidden));
    btn.textContent = more.hidden ? "Show the rest" : "Hide the rest";
  });
</script>