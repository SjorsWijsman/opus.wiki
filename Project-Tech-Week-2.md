## I. Write, sketch and design
### Job Story
When I am looking for new matches on a dating app, I want to see their favourite auditory or visual art, so I can find people with similar creative interests.

### Wireframes and -flow
![Wireflow](https://github.com/SjorsWijsman/project-tech/blob/master/documentation/week%202/Wireflow.png)


## II. Static site
### HTML Breakdown
#### Discover
```
<header>
  <a>Chat</a>
  <h1>Discover</h1>
  <a>Profile</a>
</header>
<main>
 <section class="image-carousel">
    <img>
  </section>
  <section class="details">
    <h3>Person, 20</h3>
    <p>Student Communication & Multimedia Design</p>
  </section>
  <section class="button-box">
    <button>Skip</button>
    <button>Like</button>
  </section>
</main>
```

#### Profile
```
<header>
  <a>Chat</a>
  <h1>Profile</h1>
  <a>Discover</a>
</header>
<main>
  <section class="profile-overview">
    <img>
    <h3>Your Name</h3>
    <p>20</p>
  </section>
  <section class="opus-settings">
    <h3>Opus</h3>
    <p>Opus is a new feature that allows you to share your own or favourite art instead of selfies, finding matches with similar creative interests.</p>
    <label>
      <span>Turn on Opus: </span>
      <input type="checkbox">
    </label>
    <a>Upload your art</a>
  </section>
</main>
```

#### Add Artwork
```
<header>
  <a>Chat</a>
  <h1>Upload Art</h1>
  <a>Profile</a>
</header>
<main>
  <form>
    <label>
      <span>Artwork Upload</span>
      <input type="file" name="artwork" accept=".jpg,.jpeg,.png">
    </label>
    <label>
      <span>Title</span>
      <input type="text" placeholder="Title of artwork">
    </label>
    <label>
      <span>Artform</span>
      <input type="text" placeholder="eg. Painting">
    </label>
    <label>
      <span>Own Work</span>
      <input type="checkbox">
    </label>
    <button>Upload</button>
  </form>
</main>
```

### Prototype Result
The first prototype of Opus allows the user to switch to "Opus mode" where he can upload his favourite artwork. This artwork now shows up as his profile picture. Additionally, Opus now shows artwork of others instead of their selfies on the Discover page.  

![Prototype Result GIF](https://media.giphy.com/media/h8CNGZS8BQmIZEQd35/giphy.gif)