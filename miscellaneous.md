## Miscellaneous

### Cats

I have two cute cats, Pooh and Purple. Hover over them, then click.

<div class="cats">
  <figure class="cat">
    <button type="button" id="pooh" class="cat-stage" aria-label="Feed Pooh">
      <img class="cat-pic sit" src="imgs/pooh.webp" alt="Pooh, a fluffy cream-white cat with blue eyes, sitting">
      <img class="cat-pic open" src="imgs/pooh_open.webp" alt="">
      <img class="treat t1" src="imgs/cookie_fish.svg" alt="">
      <img class="treat t2" src="imgs/cookie_nugget.svg" alt="">
      <img class="treat t3" src="imgs/cookie_fish.svg" alt="">
      <img class="treat t4" src="imgs/cookie_nugget.svg" alt="">
      <span class="cat-tag">Feed me</span>
    </button>
    <figcaption><strong>Pooh 噗噗</strong>British Longhair, golden point boy</figcaption>
  </figure>
  <figure class="cat">
    <button type="button" id="purple" class="cat-stage" aria-pressed="false" aria-label="Dress Purple up">
      <img class="cat-pic" src="imgs/purple.webp" alt="Purple, a fluffy cream cat with green eyes">
      <img class="crown" src="imgs/grape_crown.svg" alt="">
      <img class="necklace" src="imgs/grape_necklace.svg" alt="">
      <span class="cat-tag">Dress me up</span>
    </button>
    <figcaption><strong>Purple 葡萄</strong>British Longhair, lilac golden shaded girl</figcaption>
  </figure>
</div>

### Hobbies

Painting, calligraphy, film photography, skateboarding, basketball, golf, and jazz drums.

<script>
  // Pooh: a click opens his mouth and the cookies fly in. Purple: a click puts her crown and necklace on or off.
  (function () {
    var pooh = document.getElementById('pooh'), purple = document.getElementById('purple'), timer;
    new Image().src = 'imgs/pooh_open.webp';
    pooh.addEventListener('click', function () {
      clearTimeout(timer);
      pooh.classList.remove('eating');
      void pooh.offsetWidth;  // restarts the animation on a quick second click
      pooh.classList.add('eating');
      timer = setTimeout(function () { pooh.classList.remove('eating'); }, 2600);
    });
    purple.addEventListener('click', function () {
      var on = purple.classList.toggle('dressed');
      purple.setAttribute('aria-pressed', String(on));
    });
  })();
</script>
