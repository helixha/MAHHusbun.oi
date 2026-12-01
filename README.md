# MAHHusbun.oi
FORR MAH HUSBANDD
Press+Start+2P&display=swap" rel="stylesheet" />

  <style>
    /* Reset and base styling */
    * {<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Gift For My Husbun :3 - Pixel Art</title>
  <!-- Load Google Font for authentic retro pixel typography -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: linear-gradient(180deg, #ffe3ec 0%, #ffc2d4 55%, #ffb3c6 100%);
      font-family: 'Press Start 2P', monospace;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    /* Subtle pixel grid overlay on the background */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(to right, rgba(255, 255, 255, 0.25) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.25) 1px, transparent 1px);
      background-size: 24px 24px;
      pointer-events: none;
      z-index: 0;
    }

    /* Main responsive container */
    .scene-wrapper {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 720px;
      height: 100%;
      max-height: 680px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    /* Pixel art canvas */
    canvas#pixelCanvas {
      width: 100%;
      height: 100%;
      max-width: 640px;
      max-height: 540px;
      image-rendering: pixelated;
      image-rendering: crisp-edges;
      cursor: pointer;
      filter: drop-shadow(0 12px 24px rgba(180, 40, 80, 0.2));
    }

    /* Cute interactive hint pill at the bottom */
    .hint-badge {
      margin-top: 12px;
      padding: 10px 16px;
      background-color: #fff0f5;
      border: 4px solid #ff4d6d;
      box-shadow: 4px 4px 0px #c9184a;
      color: #c9184a;
      font-size: clamp(9px, 2.2vw, 11px);
      text-align: center;
      line-height: 1.6;
      border-radius: 4px;
      animation: badgeFloat 2.4s ease-in-out infinite;
    }

    /* Progress tracker pills for the 3 gifts */
    .gift-tracker {
      display: flex;
      gap: 8px;
      margin-top: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .tracker-pill {
      padding: 6px 10px;
      font-size: 9px;
      background: #fff0f5;
      border: 3px solid #ff8fa3;
      color: #803c52;
      border-radius: 4px;
      box-shadow: 2px 2px 0px #c9184a;
      transition: all 0.2s ease;
    }

    .tracker-pill.found {
      background: #ffd166;
      border-color: #2b192e;
      color: #2b192e;
      box-shadow: 2px 2px 0px #2b192e;
    }

    @keyframes badgeFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-4px); }
    }

    /* Shared Pixel Overlay Modal Styles */
    .pixel-overlay {
      position: fixed;
      inset: 0;
      background: rgba(43, 25, 46, 0.7);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
      padding: 16px;
      animation: fadeIn 0.22s ease-out;
    }

    .pixel-overlay.open {
      display: flex;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .pixel-modal-card {
      background: #fff9fb;
      border: 4px solid #2b192e;
      box-shadow:
        inset 0 0 0 4px #ffc2d4,
        8px 8px 0px #c9184a;
      max-width: 500px;
      width: 100%;
      padding: 22px 18px 18px;
      position: relative;
      color: #2b192e;
      animation: popUp 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      max-height: 88vh;
      overflow-y: auto;
    }

    @keyframes popUp {
      from { transform: scale(0.85) translateY(12px); opacity: 0; }
      to { transform: scale(1) translateY(0); opacity: 1; }
    }

    .modal-header {
      font-size: clamp(11px, 2.8vw, 14px);
      color: #c9184a;
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 3px dashed #ff8fa3;
      text-align: center;
      line-height: 1.5;
    }

    .modal-body {
      font-size: clamp(9px, 2.2vw, 11px);
      line-height: 1.85;
      color: #4a2536;
      white-space: pre-line;
    }

    .letter-signoff {
      margin-top: 14px;
      font-size: clamp(9px, 2.3vw, 11px);
      color: #ff4d6d;
      text-align: right;
    }

    /* Bouquet Flower Meaning Cards */
    .flower-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin: 10px 0 14px;
    }

    .flower-item {
      background: #fff0f5;
      border: 3px solid #ff8fa3;
      padding: 10px;
      border-radius: 4px;
      font-size: clamp(8px, 2.1vw, 10px);
      line-height: 1.7;
    }

    .flower-item strong {
      color: #c9184a;
      display: block;
      margin-bottom: 4px;
    }

    .pick-petal-box {
      background: #fff3b0;
      border: 3px dashed #f77f00;
      padding: 10px;
      text-align: center;
      font-size: clamp(8px, 2.1vw, 10px);
      line-height: 1.6;
      color: #582f0e;
      margin-bottom: 12px;
      min-height: 54px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Interactive 6-Chocolate Box Grid */
    .choco-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin: 12px 0;
    }

    .choco-slot {
      background: #582f0e;
      border: 3px solid #2b192e;
      box-shadow: inset 0 0 0 3px #7f4f24;
      padding: 12px 6px;
      text-align: center;
      cursor: pointer;
      border-radius: 6px;
      transition: transform 0.12s ease, background 0.2s ease;
      font-family: 'Press Start 2P', monospace;
      color: #fff3e0;
      font-size: 9px;
      line-height: 1.4;
      min-height: 68px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .choco-slot:hover {
      transform: translateY(-2px);
    }

    .choco-slot.eaten {
      background: #ffe3ec;
      box-shadow: inset 0 0 0 3px #ff8fa3;
      color: #c9184a;
      cursor: default;
    }

    .choco-coupon-display {
      background: #fff0f5;
      border: 3px solid #ff4d6d;
      padding: 12px;
      text-align: center;
      font-size: clamp(9px, 2.2vw, 11px);
      line-height: 1.7;
      color: #2b192e;
      min-height: 64px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Buttons */
    .pixel-btn-row {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
      margin-top: 16px;
    }

    .pixel-btn {
      padding: 10px 14px;
      background: #ff4d6d;
      color: #ffffff;
      border: 3px solid #2b192e;
      box-shadow: 3px 3px 0px #2b192e;
      font-family: 'Press Start 2P', monospace;
      font-size: 9px;
      cursor: pointer;
      transition: transform 0.1s;
    }

    .pixel-btn.secondary {
      background: #ffd166;
      color: #2b192e;
    }

    .pixel-btn:active {
      transform: translate(2px, 2px);
      box-shadow: 1px 1px 0px #2b192e;
    }
  </style>
</head>
<body>
  <div class="scene-wrapper">
    <!-- Main pixel art canvas -->
    <canvas id="pixelCanvas"></canvas>

    <!-- Interactive prompt -->
    <div class="hint-badge" id="hintBadge">✨ TAP THE BOUQUET, ENVELOPE, OR CHOCOLATES! ✨</div>

    <!-- 3-Gift Discovery Progress Bar -->
    <div class="gift-tracker">
      <div class="tracker-pill" id="trackBouquet">💐 BOUQUET: ?</div>
      <div class="tracker-pill" id="trackEnvelope">💌 LETTER: ?</div>
      <div class="tracker-pill" id="trackChoco">🍫 CHOCOS: ?</div>
    </div>
  </div>

  <!-- ====================================================================== -->
  <!-- 1. CUSTOMIZE GIFT #1: THE CENTER LOVE LETTER (#letterModal)            -->
  <!-- ====================================================================== -->
  <div class="pixel-overlay" id="letterModal" role="dialog" aria-modal="true">
    <div class="pixel-modal-card">
      <div class="modal-header" id="letterTitle">💖 DEAR HUSBUNNNN, 💖</div>
      <div class="modal-body" id="letterContent">
        This is a gift to my mosttt precious sweeett boyyy in the whole entire world!! 

        I wanted to make you this gift since earlier when i was making the LoveJar that was a huge flop... And yeah... but anyways i feel like this is more of a personalizeddd gift forr youu mll

        I want you to know that im so soooo grateful for you being in my life.I never really thought that i would get to feel so seen my whole life. 
        I wished i could tell you this from the very start that you're the most hardworking, kindest, and most understanding person i've ever met, and you're everything to me.
        I just couldnt bare to see you crumble up or something it hurts me to see you trying so hard yet you're still struggling. I just wished i could take some of those weigth off your shoulders.
        I just wished i ws there... so i could give you the most biggest hug i could ever give to you and kiss allll of the imperfections that you think that you have, then i would tell you how much i love you and that i'm proud of everything that you do and will always be.
        I really want you to feel like you are wanted, heard, apprieciated, and more of the good things a person can feel. I want you to feel chosen; that you would finally feel that someone would accept you for who you are.
        And just know im willing to actually do that. 
        
        I want you to be happy. I wish i could have the power to just ease whats ever in your mind. In my part, i really from the bottom of my heart i want to watch you succeed even if its without me.
        Because i really want you to be happy my sweet boy. Seeing you happy also makes me happy. I want you to succeed that you can finally get to have the stuff you wanted to get without needing to worry how much it would cost you, for you to not worry about what you're going to cook because of the ingredients lacking in the refrigerator,
        to be able to help your mom without having to work too much, to be able to help the people easily. 
        My wish is that you'llbe able to live the life you've always dreamed off. Go buy cars, buy the clothes you like, go on a vacation that you've always wanted to do. All of those things.
        I believe in you in everything that you do, Bence. Dont ever think for a day that you'll ruin what we have or that you've failed me, no, you didnt. If something were to happen; it was me. 
        
        My dearest, I wish i could get a house and live with you just as we planned. We would meet and go to the mountains, hike, and travel just where ever, I would visit there in budapest. but no.. 
        Its my fault that i didnt have enough time to spend with you and time to give to be there for you. My love, you were so patient, gentle, and such a loving person that you got to convince me to stay longer and you became my reason why 
        i stayed in this world. You never failed me. just know that. 

        I always thought that you're slipping through my fingers... because i never want to let go off you. Like we dont talk much, but i know that's because we're both really busy with our own lives and i dont really want to bother you or anything.
        I understand that but its my mind that really wont let me rest ever. Im scared of hurting you and loosing you that it just physically hurts. I reall hate that about myself because i know that sometimes im just the main problem.
        It's my fault that i cant and not because i choose to not its just that my time in this world its so short. its my fault that i cant get to love you to my full potential because i always felt that im running out of time, yet i hold myself back to keeping you 
        because i would never want to cage you. I would never want to keep you but at the same time i do, and yes, i know thats a very selfish thing to say but still. I want you to enjoy your own time, and i want you to be free. 

        You're always saying that youre not perfect at all. its true that nobody is perfect, but i refuse to believe that because to me even though you got your imperfections your the clostest to perfection to me. 
        You want to be perfect for me? fine, its simple, just stay who you are and dont change at all. I would always love you the way you are. I want you to hear the words that you've always wanted to hear. I want you to act the way you act without feeling like you're judged by me. 
        You are my beautiful boy, and i love you. More that words could ever express. 

        I know that everything is hard right now and everything is stressful, but i know that you'll get out of this awful situation that you're in. That you'll strive to become whatever you dreamed of being.
        My sweet boy, dont ever think for a second that you are not worth it because i was willing to fight myself life and death for you and im willing to risk it all for you. I do that because i know that you are worth it. To me you are the universe itself that i just revolve around.

        Even if theres an ocean between us and even though we're both far from each other. My love, i still love you. I am willing to go through all my suffering again and im willing to endure it, if it just meant that i'll get to meet you and to spend more time with you. Let me tell you that everytime you ever think that i'd choose someone over you.
        You dont have to worry, because that person that i would choose would still be you and only you. You dont realize how much i really do love you, i want you, and i want all of you. You and me, and if i cant have you. Then i pray with all of my heart that you'll always be safe,
        and you will find love your own way. And if ever... you'll find someone else; I hope that she is gentle enough to understand your soul, she will be able to say the words that sounds like melody to your ears, i hope that she will be as precious as gem to you, someone that is loving and kind,
        someone that will not burden you like i did, someone that will give enough effort for you to feel seen and safe with, I hope that she will be someone that is willing to make you gifts by hand and is mature enough to understand that expensive doesnt always mean that you love them more, 
        but rather than just an item bought with money with love, and not an item made with love, time, and effort. Someone that is fit with you, someone that can make you smile everytime, everyday, every second you see them, and every time you spend time with them. i really hope so... you deserve so much more than me.
        Someone, where there will come a time where you will need them and they will be there for you always. She will make you laugh so much that you'll forget what bad just happend; instead of you feeling unheard and confused at the end of the conversation, it will end with your mind eased and relaxed.
        All things i dont even know if i did because of my incompetence i guess... I know i shouldve been better, but ohhh wellll

        Anyways...Thank you for being my sweeett boyyyy, my safe place, and my sweetest husbun. Iloveeyouuumoreeee from the end of the universe and back. MWAAAAAHHHH i love you babbbyyyy i hope you like what i made;3 also sorry for the longggggg letterr xd
      </div>
      <div class="letter-signoff" id="letterSignoff">Alwaysss yours, Wifebunnnn:3 </Wifebunnnn:3> 💕</div>
      <div class="pixel-btn-row">
        <button class="pixel-btn" data-close="letterModal">CLOSE LETTER</button>
      </div>
    </div>
  </div>

  <!-- ====================================================================== -->
  <!-- 2. CUSTOMIZE GIFT #2: THE LEFT FLOWER BOUQUET (#bouquetModal)          -->
  <!-- ====================================================================== -->
  <div class="pixel-overlay" id="bouquetModal" role="dialog" aria-modal="true">
    <div class="pixel-modal-card">
      <div class="modal-header">💐 A BOUQUET JUST FOR YOU 💐</div>
      <div class="flower-list">
        <!-- Customize each flower's personal meaning below! -->
        <div class="flower-item">
          <strong>🌹 PINK ROSES — DEEP LOVE</strong>
          For the way you always make me feel cherished, safe, and loved every single day.
        </div>
        <div class="flower-item">
          <strong>🌻 SUNFLOWER — YOUR WARMTH</strong>
          Because your voice and laugh brighten up even my heaviest days instantly.
        </div>
        <div class="flower-item">
          <strong>💜 LAVENDER — PURE COMFORT</strong>
          For how peaceful life feels whenever I am with you, mahhh Husbun.
        </div>
      </div>

      <!-- Interactive random compliment petal picker -->
      <div class="pick-petal-box" id="petalDisplay">
        🌼 Tap "PICK A FLOWER" below for a sweet reason I adore you!
      </div>

      <div class="pixel-btn-row">
        <button class="pixel-btn secondary" id="pickPetalBtn">🌼 PICK A FLOWER</button>
        <button class="pixel-btn" data-close="bouquetModal">CLOSE BOUQUET</button>
      </div>
    </div>
  </div>

  <!-- ====================================================================== -->
  <!-- 3. CUSTOMIZE GIFT #3: THE RIGHT CHOCOLATE BOX (#chocolateModal)        -->
  <!-- ====================================================================== -->
  <div class="pixel-overlay" id="chocolateModal" role="dialog" aria-modal="true">
    <div class="pixel-modal-card">
      <div class="modal-header">🍫 SWEET LOVEYYYY CHOCOLATES 🍫</div>
      <div class="modal-body" style="text-align: center; margin-bottom: 6px;">
        Tap a chocolate piece to take a bite &amp; reveal a sweet coupon/something from meeee or nth HEHEHEEHEH!
      </div>

      <!-- 6 Clickable Chocolates (Coupons are customized in the JS array CHOCO_COUPONS below) -->
      <div class="choco-grid" id="chocoGrid"></div>

      <div class="choco-coupon-display" id="chocoCouponDisplay">
        💝 Pick any chocolate above to unwrap your treat!
      </div>

      <div class="pixel-btn-row">
        <button class="pixel-btn" data-close="chocolateModal">CLOSE BOX</button>
      </div>
    </div>
  </div>

  <!-- ====================================================================== -->
  <!-- 4. MASTER COLLECTOR BONUS MODAL (Unlocks after opening all 3 gifts!)   -->
  <!-- ====================================================================== -->
  <div class="pixel-overlay" id="bonusModal" role="dialog" aria-modal="true">
    <div class="pixel-modal-card" style="box-shadow: inset 0 0 0 4px #ffd166, 8px 8px 0px #2b192e;">
      <div class="modal-header">🏆 100% LOVE UNLOCKED! 🏆</div>
      <div class="modal-body" style="text-align: center;">
        You found all 3 surprise gifts, MY SWEEETTT BOYYY!! 🎉💖

        <!-- Customize your final secret reward message below! -->
        Redeem this screen anytime for:
        ✨ UNNNLIIIMIIITEDDD CUDDLESS N KISSSESSS ✨

        5201314 !
      </div>
      <div class="pixel-btn-row">
        <button class="pixel-btn secondary" id="celebrateAgainBtn">🎆 MORE HEARTS!</button>
        <button class="pixel-btn" data-close="bonusModal">YAY! 💖</button>
      </div>
    </div>
  </div>

  <script>
    /**
     * ============================================================================
     * CUSTOMIZABLE SURPRISE DATA (EDIT THESE MESSAGES FOR HUSBUN!)
     * ============================================================================
     */

    // 1. Random compliments shown when he clicks "PICK A FLOWER" inside the Bouquet modal
    const FLOWER_COMPLIMENTS = [
      "🌸 Reason #1: You just being there literally fixes everything.",
      "🌺 Reason #2: You are the cutest husbun in the universe.",
      "🌻 Reason #3: I love how hard you try and how big your heart is.",
      "🌷 Reason #4: Every day with you feels like my favorite adventure.",
      "🌼 Reason #5: YOUR GAY HAHAHAHAHA IM WHEEZING WHILE MAKING THIS IM SO SORRY(bonus LOL).",
      "💐 Reason #6: i lwky cant stand you ragebaiting me but its alr bc i love you"
    ];

    // 2. The 6 Chocolate Box Treats/Coupons (he unlocks one each time he bites a chocolate!)
    const CHOCO_COUPONS = [
      { icon: "🍫", label: "TRUFFLE", reward: "🎟️ COUPON: 1 Free MWAHAHAHAHHHh!" },
      { icon: "🍓", label: "BERRY", reward: "🎟️ BLULU: you should wear cat ear for me this (JSS SAYINGGG)" },
      { icon: "🍮", label: "CARAMEL", reward: "🎟️ COUPON: You can ask me 2 questions" },
      { icon: "🍪", label: "CRUNCH", reward: "🎟️ COUPON: movie dateeee?? eyyy eyyy??? (you pick tho)" },
      { icon: "🍯", label: "NOUGAT", reward: "🎟️ BLULU: I js know your cheating on me with your blanket or smt:c (me sad now)" },
      { icon: "💖", label: "HEART", reward: "🎟️ GOLDEN TICKET: Unlimited Forehead Kisses & Hugs Forever!" }
    ];

    /**
     * ============================================================================
     * CUTE PIXEL ART "I LOVE YOU HUSBUN" ANIMATION ENGINE
     * ============================================================================
     */

    const canvas = document.getElementById('pixelCanvas');
    const ctx = canvas.getContext('2d');

    // Logical pixel resolution (160x135 gives chunky, adorable 16-bit style pixels)
    const LOGICAL_W = 160;
    const LOGICAL_H = 135;

    // Color palette for all pixel sprites
    const PALETTE = {
      '.': null,         // Transparent
      'K': '#2b192e',    // Dark plum outline (softer & cuter than pure black)
      'W': '#ffffff',    // Pure white highlight
      'P': '#ff4d6d',    // Vibrant pink-red
      'L': '#ff8fa3',    // Light pastel pink
      'D': '#c9184a',    // Deep crimson shadow
      'Y': '#ffd166',    // Warm sunny yellow
      'O': '#f77f00',    // Sweet orange/gold
      'G': '#52b788',    // Fresh leaf green
      'E': '#2d6a4f',    // Dark leaf green
      'B': '#7f4f24',    // Milk chocolate brown
      'C': '#582f0e',    // Dark chocolate brown
      'M': '#ddb892',    // Caramel / nougat tan
      'S': '#bde0fe',    // Soft sky wrapper blue
      'U': '#a2d2ff',    // Wrapper shadow blue
      'V': '#cdb4db',    // Lavender flower petal
      'R': '#ff758f',    // Ribbon rose pink
      'F': '#fff3e0',    // Envelope cream paper
      'T': '#f5ebe0'     // Envelope shading cream
    };

    // ==========================================================================
    // PIXEL ART SPRITE MATRICES
    // ==========================================================================

    // 1. Cute Pixel Heart (9x8)
    const HEART_SPRITE = [
      ".KK...KK.",
      "KPPK.KPPK",
      "KPWPPWPPK",
      "KPPPPPPPK",
      ".KPPPPDK.",
      "..KPPDK..",
      "...KDK...",
      "....K...."
    ];

    // 2. Twinkling Sparkle Star (7x7) - Frame 1 & Frame 2
    const SPARKLE_BIG = [
      "...Y...",
      "...Y...",
      "..YWY..",
      "YYWWWYY",
      "..YWY..",
      "...Y...",
      "...Y..."
    ];

    const SPARKLE_SMALL = [
      ".......",
      "...Y...",
      "..YWY..",
      ".YWWWY.",
      "..YWY..",
      "...Y...",
      "......."
    ];

    // 3. Cute Flower Bouquet Sprite (32x33)
    const BOUQUET_SPRITE = [
      ".........KKK.......KKK..........",
      "........KPPPK.....KVVVK.........",
      ".......KPWWPPK...KVWWVVK........",
      "......KPPPPPPPK.KVVVVVVVK.......",
      ".....KPPDDDDPPPKVVVKKKVVVK......",
      "....KKKPPDDPPPKKKVVKYYKVVKK.....",
      "...KYYYKPPPPPKYYYKVKYYKVKYYK....",
      "..KYYYYYKPPPKYYYYYKKVVKKYYYYK...",
      "..KYYOYYKKGKKYYOYYKKGGKKYYOYK...",
      "..KYYYYYKGGGKYYYYYKGGGGKYYYYK...",
      "...KYYYKGGGGGKYYYKGGGGGGKYYK....",
      "....KKKGGGGGGGK-KGGGGGGGGKK.....",
      ".....KGGGGGGGGGGGGGGGGGGGK......",
      "....KGEGGGGGGGGGGGGGGGGGEGK.....",
      "....KGGEEGGGGGGGGGGGGGEEGGK.....",
      ".....KGGGEEGGGGGGGGGEEGGGK......",
      "......KSSSSGGGGGGGGSSSSSK.......",
      ".....KSSSSSSGGGGGGSSSSSSSK......",
      "....KSUUUUUUSSGGGSSUUUUUUSSK....",
      "....KSUUUUUUUUSSSSUUUUUUUUSSK...",
      ".....KSUUUUUUUUUSUUUUUUUUSSK....",
      "......KSUUUUUUUUUUUUUUUUSSK.....",
      ".......KSUUUUUKKKKKUUUUSSK......",
      "........KSUUUKRRRRRKUUSSK.......",
      ".........KSUKRRWWWRRKSSK........",
      "..........KKRRRRRRRRRKK.........",
      "..........KRRKRRRRRKRRK.........",
      "..........KRRKSSSSSKRRK.........",
      "...........KK.KSSSK.KK..........",
      "..............KSSSK.............",
      "...............KSK..............",
      "................K...............",
      "................................"
    ];

    // 4. Cute Heart-Shaped Box of Chocolates (32x28)
    const CHOCOLATE_BOX_SPRITE = [
      "....KKKKKK..........KKKKKK......",
      "..KKPPPPPPKK......KKPPPPPPKK....",
      ".KPPWWWWPPPPKK..KKPPPPPPDPPPK...",
      "KPPWWPPPPPPPPPKKPPPPPPPPDDPPPK..",
      "KPPWPPPPPPPPPPPPPPPPPPPPDDPPPK..",
      "KPPPPPPPPPPPPPPPPPPPPPPPDDPPPK..",
      "KPPDDDDDDDDDDDDDDDDDDDDDDDDPPK..",
      ".KPDDDDDDDDDDDDDDDDDDDDDDDDPK...",
      ".KPDKKKKKKKKKKKKKKKKKKKKKKDPK...",
      "..KDKBBBBBBKMMMMMMKCCCCCCKDK....",
      "..KDKBWWWWBKMWWWWMKCWWWWCKDK....",
      "...KKBBBBBBKMMMMMMKCCCCCCKK.....",
      "...KKBBBBBBKMMMMMMKCCCCCCKK.....",
      "....KKKKKKKKKKKKKKKKKKKKKK......",
      "....KCCCCCCKPPPPPPKBBBBBBK......",
      ".....KCWWWCKPWWWWPKBWWWWBK......",
      ".....KCCCCCKPPPPPPKBBBBBBK......",
      "......KKKKKKKKKKKKKKKKKKK.......",
      ".......KDDDDDDDDDDDDDDDK........",
      "........KDDDDDDDDDDDDDK.........",
      ".........KDDDDDDDDDDDK..........",
      "..........KDDDDDDDDDK...........",
      "...........KDDDDDDDK............",
      "............KDDDDDK.............",
      ".............KDDDK..............",
      "..............KDK...............",
      "...............K................",
      "................................"
    ];

    // 5. Cute Pixel Love Letter Envelope (22x16)
    const ENVELOPE_SPRITE = [
      "KKKKKKKKKKKKKKKKKKKKKK",
      "KFFFFFFFFFFFFFFFFFFFFK",
      "KFFKFFFFFFFFFFFFFFKFFK",
      "KFFFKFFFFFFFFFFFFKFFFK",
      "KFFFFKFFFFFFFFFFKFFFFK",
      "KFFFFFKFFFFFFFFKFFFFFK",
      "KFFFFFFKFFKKFFKFFFFFFK",
      "KFFFFFFFKPPPPKFFFFFFFK",
      "KFFFFFFKPPPPPPKFFFFFFK",
      "KFFFFFK.KPPPPK.KFFFFFK",
      "KFFFFK...KPPK...KFFFFK",
      "KFFFK.....KK.....KFFFK",
      "KFFKTTTTTTTTTTTTTTKFFK",
      "KFKTTTTTTTTTTTTTTTTKFK",
      "KKTTTTTTTTTTTTTTTTTTKK",
      "KKKKKKKKKKKKKKKKKKKKKK"
    ];

    // 6. Custom Crisp 5x7 Pixel Font for "A GIFT FOR MY HUSBUN :3 (ILOVE YOU MWAAAAHH)"
    const PIXEL_FONT = {
      'A': [
        ".111.",
        "1...1",
        "1...1",
        "11111",
        "1...1",
        "1...1",
        "1...1"
      ],
      'G': [
        ".1111",
        "1....",
        "1....",
        "1..11",
        "1...1",
        "1...1",
        ".111."
      ],
      'F': [
        "11111",
        "1....",
        "1....",
        "1111.",
        "1....",
        "1....",
        "1...."
      ],
      'T': [
        "11111",
        "..1..",
        "..1..",
        "..1..",
        "..1..",
        "..1..",
        "..1.."
      ],
      'R': [
        "1111.",
        "1...1",
        "1...1",
        "1111.",
        "1.1..",
        "1..1.",
        "1...1"
      ],
      'M': [
        "1...1",
        "11.11",
        "1.1.1",
        "1...1",
        "1...1",
        "1...1",
        "1...1"
      ],
      'W': [
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        "1.1.1",
        "11.11",
        "1...1"
      ],
      'I': [
        "11111",
        "..1..",
        "..1..",
        "..1..",
        "..1..",
        "..1..",
        "11111"
      ],
      'L': [
        "1....",
        "1....",
        "1....",
        "1....",
        "1....",
        "1....",
        "11111"
      ],
      'O': [
        ".111.",
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        ".111."
      ],
      'V': [
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        ".1.1.",
        ".1.1.",
        "..1.."
      ],
      'E': [
        "11111",
        "1....",
        "1....",
        "1111.",
        "1....",
        "1....",
        "11111"
      ],
      'Y': [
        "1...1",
        "1...1",
        ".1.1.",
        "..1..",
        "..1..",
        "..1..",
        "..1.."
      ],
      'U': [
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        "1...1",
        ".111."
      ],
      'H': [
        "1...1",
        "1...1",
        "1...1",
        "11111",
        "1...1",
        "1...1",
        "1...1"
      ],
      'S': [
        ".1111",
        "1....",
        "1....",
        ".111.",
        "....1",
        "....1",
        "1111."
      ],
      'B': [
        "1111.",
        "1...1",
        "1...1",
        "1111.",
        "1...1",
        "1...1",
        "1111."
      ],
      'N': [
        "1...1",
        "11..1",
        "1.1.1",
        "1..11",
        "1...1",
        "1...1",
        "1...1"
      ],
      ':': [
        "...",
        ".1.",
        ".1.",
        "...",
        ".1.",
        ".1.",
        "..."
      ],
      '3': [
        "1111.",
        "....1",
        "....1",
        ".111.",
        "....1",
        "....1",
        "1111."
      ],
      '(': [
        "..1",
        ".1.",
        "1..",
        "1..",
        "1..",
        ".1.",
        "..1"
      ],
      ')': [
        "1..",
        ".1.",
        "..1",
        "..1",
        "..1",
        ".1.",
        "1.."
      ],
      ' ': [
        "...",
        "...",
        "...",
        "...",
        "...",
        "...",
        "..."
      ]
    };

    // ==========================================================================
    // PIXEL RENDERING HELPERS
    // ==========================================================================

    /**
     * Draws a 2D pixel sprite matrix onto the canvas at logical coordinates (x, y)
     */
    function drawSprite(sprite, x, y, scale = 1) {
      const startX = Math.round(x);
      const startY = Math.round(y);
      for (let row = 0; row < sprite.length; row++) {
        const line = sprite[row];
        for (let col = 0; col < line.length; col++) {
          const colorKey = line[col];
          const color = PALETTE[colorKey];
          if (color) {
            ctx.fillStyle = color;
            ctx.fillRect(
              Math.round(startX + col * scale),
              Math.round(startY + row * scale),
              Math.ceil(scale),
              Math.ceil(scale)
            );
          }
        }
      }
    }

    /**
     * Draws animated, bouncing pixel text with drop shadow & outline
     */
    function drawPixelText(text, centerX, baseY, time, phaseOffset = 0, fillColor = '#ff4d6d') {
      const letterSpacing = 1;
      // Calculate total pixel width of the phrase
      let totalWidth = 0;
      for (let i = 0; i < text.length; i++) {
        const glyph = PIXEL_FONT[text[i]] || PIXEL_FONT[' '];
        totalWidth += glyph[0].length + (i < text.length - 1 ? letterSpacing : 0);
      }

      let cursorX = Math.round(centerX - totalWidth / 2);

      for (let i = 0; i < text.length; i++) {
        const ch = text[i];
        const glyph = PIXEL_FONT[ch] || PIXEL_FONT[' '];
        const charWidth = glyph[0].length;

        // Cute wave bounce per letter
        const bounceY = Math.round(Math.sin(time * 4.5 + i * 0.55 + phaseOffset) * 1.6);
        const drawY = baseY + bounceY;

        // Pass 1: Draw dark plum pixel outline around each letter
        ctx.fillStyle = '#2b192e';
        for (let r = 0; r < glyph.length; r++) {
          for (let c = 0; c < charWidth; c++) {
            if (glyph[r][c] === '1') {
              ctx.fillRect(cursorX + c - 1, drawY + r, 3, 1);
              ctx.fillRect(cursorX + c, drawY + r - 1, 1, 3);
              // Drop shadow
              ctx.fillRect(cursorX + c, drawY + r + 2, 1, 1);
            }
          }
        }

        // Pass 2: Draw main colorful fill
        ctx.fillStyle = fillColor;
        for (let r = 0; r < glyph.length; r++) {
          for (let c = 0; c < charWidth; c++) {
            if (glyph[r][c] === '1') {
              ctx.fillRect(cursorX + c, drawY + r, 1, 1);
            }
          }
        }

        // Pass 3: Subtle top-row glossy highlight
        ctx.fillStyle = '#fff0f5';
        for (let c = 0; c < charWidth; c++) {
          if (glyph[0][c] === '1') {
            ctx.fillRect(cursorX + c, drawY, 1, 1);
          }
        }

        cursorX += charWidth + letterSpacing;
      }
    }

    // ==========================================================================
    // FLOATING HEARTS & SPARKLES PARTICLE SYSTEM
    // ==========================================================================

    const floatingHearts = [];
    const burstParticles = [];

    // Seed initial gentle floating background hearts
    for (let i = 0; i < 12; i++) {
      floatingHearts.push({
        x: Math.random() * LOGICAL_W,
        y: Math.random() * LOGICAL_H,
        speedY: 6 + Math.random() * 8,
        wobbleOffset: Math.random() * Math.PI * 2,
        wobbleAmp: 2 + Math.random() * 3,
        scale: Math.random() > 0.65 ? 1 : 0.75
      });
    }

    // Sparkle anchor positions around the bouquet & chocolates
    const SPARKLE_SPOTS = [
      { x: 22, y: 50, phase: 0.0 },
      { x: 74, y: 46, phase: 1.5 },
      { x: 132, y: 52, phase: 3.1 },
      { x: 18, y: 102, phase: 2.2 },
      { x: 82, y: 108, phase: 0.8 },
      { x: 138, y: 100, phase: 4.0 }
    ];

    /**
     * Spawns an adorable burst of mini hearts & stars when user clicks/taps
     */
    function spawnLoveBurst(logicalX, logicalY) {
      const colors = ['#ff4d6d', '#ff8fa3', '#ffd166', '#cdb4db', '#ffffff'];
      for (let i = 0; i < 18; i++) {
        const angle = (Math.PI * 2 * i) / 18 + (Math.random() - 0.5) * 0.3;
        const speed = 18 + Math.random() * 28;
        burstParticles.push({
          x: logicalX,
          y: logicalY,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed - 12,
          life: 1.0,
          decay: 0.7 + Math.random() * 0.5,
          isHeart: i % 3 === 0,
          color: colors[i % colors.length]
        });
      }
    }

    // ==========================================================================
    // INTERACTIVE GIFTS & MODAL CONTROLLER
    // ==========================================================================

    // Hitboxes in logical coordinates (160x135) matching the 3 drawn sprites
    const GIFT_HITBOXES = {
      bouquet:  { x: 26, y: 78, w: 32, h: 33, modalId: 'bouquetModal',   trackerId: 'trackBouquet',  label: '💐 BOUQUET: FOUND!' },
      envelope: { x: 69, y: 86, w: 22, h: 16, modalId: 'letterModal',    trackerId: 'trackEnvelope', label: '💌 LETTER: READ!' },
      choco:    { x: 99, y: 82, w: 32, h: 28, modalId: 'chocolateModal', trackerId: 'trackChoco',    label: '🍫 CHOCOS: OPENED!' }
    };

    const discoveredGifts = {
      bouquet: false,
      envelope: false,
      choco: false
    };
    let bonusUnlocked = false;

    function isAnyModalOpen() {
      return document.querySelector('.pixel-overlay.open') !== null;
    }

    function openGiftModal(giftKey) {
      const gift = GIFT_HITBOXES[giftKey];
      if (!gift) return;

      // Burst hearts right over the clicked gift
      spawnLoveBurst(gift.x + gift.w / 2, gift.y + gift.h / 2);

      // Mark gift as discovered in the bottom tracker
      if (!discoveredGifts[giftKey]) {
        discoveredGifts[giftKey] = true;
        const pill = document.getElementById(gift.trackerId);
        if (pill) {
          pill.textContent = gift.label;
          pill.classList.add('found');
        }
      }

      document.getElementById(gift.modalId).classList.add('open');
    }

    function closeModalById(modalId) {
      const el = document.getElementById(modalId);
      if (el) el.classList.remove('open');

      // Check if all 3 gifts have now been discovered to trigger Master Collector Bonus!
      if (
        !bonusUnlocked &&
        discoveredGifts.bouquet &&
        discoveredGifts.envelope &&
        discoveredGifts.choco &&
        modalId !== 'bonusModal'
      ) {
        bonusUnlocked = true;
        setTimeout(() => {
          spawnLoveBurst(40, 50);
          spawnLoveBurst(80, 40);
          spawnLoveBurst(120, 50);
          document.getElementById('bonusModal').classList.add('open');
        }, 320);
      }
    }

    // Wire up all close buttons
    document.querySelectorAll('[data-close]').forEach((btn) => {
      btn.addEventListener('click', (e) => {
        e.stopPropagation();
        closeModalById(btn.getAttribute('data-close'));
      });
    });

    // Close any modal when clicking outside its card
    document.querySelectorAll('.pixel-overlay').forEach((overlay) => {
      overlay.addEventListener('pointerdown', (e) => {
        if (e.target === overlay) {
          closeModalById(overlay.id);
        }
      });
    });

    // Bouquet "Pick a Flower" interactive compliment cycler
    let petalIndex = 0;
    const pickPetalBtn = document.getElementById('pickPetalBtn');
    const petalDisplay = document.getElementById('petalDisplay');
    pickPetalBtn.addEventListener('click', () => {
      petalDisplay.textContent = FLOWER_COMPLIMENTS[petalIndex % FLOWER_COMPLIMENTS.length];
      petalIndex++;
    });

    // Build interactive 6-Chocolate Box grid
    const chocoGrid = document.getElementById('chocoGrid');
    const chocoCouponDisplay = document.getElementById('chocoCouponDisplay');

    CHOCO_COUPONS.forEach((item, idx) => {
      const slot = document.createElement('button');
      slot.type = 'button';
      slot.className = 'choco-slot';
      slot.innerHTML = `<span style="font-size:16px;">${item.icon}</span><span>${item.label}</span>`;

      slot.addEventListener('click', () => {
        slot.classList.add('eaten');
        slot.innerHTML = `<span style="font-size:14px;">😋</span><span>NOM! 💖</span>`;
        chocoCouponDisplay.textContent = item.reward;
      });

      chocoGrid.appendChild(slot);
    });

    // Bonus fireworks button
    document.getElementById('celebrateAgainBtn').addEventListener('click', () => {
      closeModalById('bonusModal');
      spawnLoveBurst(35, 45);
      spawnLoveBurst(80, 35);
      spawnLoveBurst(125, 45);
    });

    function resizeCanvas() {
      // Set internal backing store to crisp logical pixel size
      canvas.width = LOGICAL_W;
      canvas.height = LOGICAL_H;
      ctx.imageSmoothingEnabled = false;
    }

    window.addEventListener('resize', resizeCanvas);

    // Handle pointer clicks/taps on the canvas
    function handlePointerInteraction(clientX, clientY) {
      if (isAnyModalOpen()) return;

      const rect = canvas.getBoundingClientRect();
      // Ignore clicks outside the canvas bounds
      if (
        clientX < rect.left ||
        clientX > rect.right ||
        clientY < rect.top ||
        clientY > rect.bottom
      ) {
        return;
      }

      const relX = (clientX - rect.left) / rect.width;
      const relY = (clientY - rect.top) / rect.height;

      const lx = Math.max(4, Math.min(LOGICAL_W - 4, relX * LOGICAL_W));
      const ly = Math.max(4, Math.min(LOGICAL_H - 4, relY * LOGICAL_H));

      // Check each of the 3 surprise gifts with a generous touch padding
      const pad = 4;
      for (const key of Object.keys(GIFT_HITBOXES)) {
        const box = GIFT_HITBOXES[key];
        if (
          lx >= box.x - pad &&
          lx <= box.x + box.w + pad &&
          ly >= box.y - pad &&
          ly <= box.y + box.h + pad
        ) {
          openGiftModal(key);
          return;
        }
      }

      // Otherwise spawn a cute heart burst wherever he tapped!
      spawnLoveBurst(lx, ly);
    }

    window.addEventListener('pointerdown', (e) => {
      handlePointerInteraction(e.clientX, e.clientY);
    });

    // ==========================================================================
    // MAIN ANIMATION LOOP
    // ==========================================================================

    let lastTimestamp = 0;
    let elapsedTime = 0;

    function animate(timestamp) {
      if (!lastTimestamp) lastTimestamp = timestamp;
      const dt = Math.min((timestamp - lastTimestamp) / 1000, 0.1);
      lastTimestamp = timestamp;
      elapsedTime += dt;

      // 1. Clear logical canvas
      ctx.clearRect(0, 0, LOGICAL_W, LOGICAL_H);

      // 2. Draw soft decorative pixel border frame inside card
      ctx.fillStyle = 'rgba(255, 255, 255, 0.45)';
      ctx.fillRect(4, 4, LOGICAL_W - 8, LOGICAL_H - 8);

      ctx.strokeStyle = '#ff8fa3';
      ctx.lineWidth = 1;
      ctx.strokeRect(4.5, 4.5, LOGICAL_W - 9, LOGICAL_H - 9);

      // Corner mini hearts on the card frame
      drawSprite(HEART_SPRITE, 7, 7, 1);
      drawSprite(HEART_SPRITE, LOGICAL_W - 16, 7, 1);
      drawSprite(HEART_SPRITE, 7, LOGICAL_H - 15, 1);
      drawSprite(HEART_SPRITE, LOGICAL_W - 16, LOGICAL_H - 15, 1);

      // 3. Update & draw gentle floating background hearts
      for (let i = 0; i < floatingHearts.length; i++) {
        const h = floatingHearts[i];
        h.y -= h.speedY * dt;
        if (h.y < -10) {
          h.y = LOGICAL_H + 8;
          h.x = Math.random() * LOGICAL_W;
        }
        const swayX = h.x + Math.sin(elapsedTime * 2 + h.wobbleOffset) * h.wobbleAmp;
        drawSprite(HEART_SPRITE, swayX, h.y, h.scale);
      }

      // 4. Draw soft pixel ground shadows under Bouquet, Envelope, and Chocolate Box
      ctx.fillStyle = 'rgba(201, 24, 74, 0.16)';
      // Left shadow (Bouquet)
      ctx.fillRect(26, 114, 32, 4);
      ctx.fillRect(29, 113, 26, 6);
      // Center shadow (Love Envelope)
      ctx.fillRect(70, 106, 20, 3);
      // Right shadow (Chocolates)
      ctx.fillRect(98, 114, 34, 4);
      ctx.fillRect(101, 113, 28, 6);

      // 5. Draw animated Cute Flower Bouquet (Left side, gentle bob)
      const bouquetBobY = Math.round(Math.sin(elapsedTime * 3.2) * 1.8);
      const bouquetX = GIFT_HITBOXES.bouquet.x;
      const bouquetY = GIFT_HITBOXES.bouquet.y + bouquetBobY;
      drawSprite(BOUQUET_SPRITE, bouquetX, bouquetY, 1);

      // 6. Draw animated Heart-Shaped Box of Chocolates (Right side, counter-bob)
      const chocoBobY = Math.round(Math.sin(elapsedTime * 3.2 + Math.PI) * 1.8);
      const chocoX = GIFT_HITBOXES.choco.x;
      const chocoY = GIFT_HITBOXES.choco.y + chocoBobY;
      drawSprite(CHOCOLATE_BOX_SPRITE, chocoX, chocoY, 1);

      // 7. Draw permanent clickable Pixel Love Letter Envelope in the center
      const envBobY = Math.round(Math.sin(elapsedTime * 4.0) * 1.5);
      const envX = GIFT_HITBOXES.envelope.x;
      const envY = GIFT_HITBOXES.envelope.y + envBobY;
      drawSprite(ENVELOPE_SPRITE, envX, envY, 1);

      // Floating mini hearts above unclicked gifts to invite him to tap them!
      const inviteBob = Math.round(Math.sin(elapsedTime * 5) * 1.3);
      if (!discoveredGifts.bouquet) {
        drawSprite(HEART_SPRITE, bouquetX + 12, bouquetY - 9 + inviteBob, 0.8);
      }
      if (!discoveredGifts.envelope) {
        drawSprite(HEART_SPRITE, envX + 7, envY - 9 - inviteBob, 0.8);
      }
      if (!discoveredGifts.choco) {
        drawSprite(HEART_SPRITE, chocoX + 12, chocoY - 9 + inviteBob, 0.8);
      }

      // 8. Draw Animated Bouncing Pixel Text: "A GIFT FOR MY HUSBUN :3" & "(ILOVE YOU MWAAAAHH)"
      drawPixelText("A GIFT FOR MY", LOGICAL_W / 2, 13, elapsedTime, 0, '#ff4d6d');
      drawPixelText("HUSBUN :3", LOGICAL_W / 2, 24, elapsedTime, 1.1, '#c9184a');
      drawPixelText("(ILOVE YOU MWAAAAHH)", LOGICAL_W / 2, 36, elapsedTime, 2.2, '#ff4d6d');

      // Cute flanking hearts next to "HUSBUN :3"
      const sideHeartBob = Math.round(Math.sin(elapsedTime * 4.5) * 1.5);
      drawSprite(HEART_SPRITE, 36, 23 + sideHeartBob, 1);
      drawSprite(HEART_SPRITE, 115, 23 - sideHeartBob, 1);

      // 9. Draw twinkling pixel sparkles around the gifts
      for (let i = 0; i < SPARKLE_SPOTS.length; i++) {
        const s = SPARKLE_SPOTS[i];
        const cycle = Math.sin(elapsedTime * 4.5 + s.phase);
        if (cycle > 0.35) {
          drawSprite(SPARKLE_BIG, s.x, s.y, 1);
        } else if (cycle > -0.25) {
          drawSprite(SPARKLE_SMALL, s.x, s.y, 1);
        }
      }

      // 10. Update & draw interactive burst particles
      for (let i = burstParticles.length - 1; i >= 0; i--) {
        const p = burstParticles[i];
        p.x += p.vx * dt;
        p.y += p.vy * dt;
        p.vy += 32 * dt; // Gentle gravity
        p.life -= p.decay * dt;

        if (p.life <= 0) {
          burstParticles.splice(i, 1);
          continue;
        }

        if (p.isHeart) {
          drawSprite(HEART_SPRITE, p.x - 4, p.y - 4, 0.8);
        } else {
          ctx.fillStyle = p.color;
          ctx.fillRect(Math.round(p.x), Math.round(p.y), 2, 2);
        }
      }

      requestAnimationFrame(animate);
    }

    // Start animation once window is fully loaded
    window.onload = function () {
      resizeCanvas();
      // Trigger a welcoming burst right in the middle on start
      spawnLoveBurst(LOGICAL_W / 2, 68);
      requestAnimationFrame(animate);
    };
  </script>
</body>
</html>
