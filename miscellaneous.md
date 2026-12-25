## Misc.
{: #misc}

### Pets

I have two cute cats, Pooh and Purple. You can play with them by clicking.

<div class="cats">
  <figure class="cat">
    <button type="button" id="pooh" class="cat-stage" aria-label="Feed Pooh">
      <img class="cat-pic sit" src="imgs/pooh.webp" width="596" height="760" alt="Pooh, a fluffy cream-white cat with blue eyes, sitting">
      <img class="cat-pic open" src="imgs/pooh_open.webp" width="596" height="760" alt="">
      <img class="treat fish t1" src="imgs/cookie_fish.svg" alt="">
      <img class="treat nugget t2" src="imgs/cookie_nugget.svg" alt="">
      <img class="treat fish t3" src="imgs/cookie_fish.svg" alt="">
      <img class="treat nugget t4" src="imgs/cookie_nugget.svg" alt="">
      <span class="cat-tag">Feed me</span>
    </button>
    <figcaption><strong>Pooh 噗噗</strong><span>British Longhair, golden shaded boy with blue eyes</span></figcaption>
  </figure>
  <figure class="cat">
    <button type="button" id="purple" class="cat-stage" aria-pressed="false" aria-label="Dress Purple up">
      <img class="cat-pic" src="imgs/purple.webp" width="596" height="856" alt="Purple, a fluffy cream cat with green eyes, sitting">
      <!-- The two drawings carry the build time, like the style sheet that places them: after an update a browser fetches both anew. -->
      <img class="crown" src="imgs/grape_crown.svg?v={{ site.time | date: '%s' }}" alt="">
      <img class="necklace" src="imgs/grape_necklace.svg?v={{ site.time | date: '%s' }}" alt="">
      <span class="cat-tag">Dress me up</span>
    </button>
    <figcaption><strong>Purple 葡萄</strong><span>British Longhair, lilac golden shaded girl with green eyes</span></figcaption>
  </figure>
</div>

### Hobbies

I also have lots of hobbies: painting, calligraphy, film photography, skateboarding, basketball, golf, and jazz drums.

<script>
  // Pooh: a click opens his mouth and the cookies fly in; a click while he is eating stops it at once.
  // Purple: a click puts her crown and necklace on, the next click takes them off.
  (function () {
    var pooh = document.getElementById('pooh'), purple = document.getElementById('purple'), timer;
    pooh.addEventListener('click', function () {
      clearTimeout(timer);
      if (pooh.classList.contains('eating')) {
        pooh.classList.remove('eating');
        return;
      }
      pooh.classList.add('eating');
      timer = setTimeout(function () { pooh.classList.remove('eating'); }, 2700);
    });
    purple.addEventListener('click', function () {
      var on = purple.classList.toggle('dressed');
      purple.setAttribute('aria-pressed', String(on));
    });
  })();
</script>
