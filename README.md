# Birthday_wishes
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#8f5de7">
    <title>Warm Wishes</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <canvas id="confetti" aria-hidden="true"></canvas>
    <div class="heart-sprinkles" aria-hidden="true">
        <span class="heart-one">♡</span>
        <span class="heart-two">♥</span>
        <span class="heart-three">♡</span>
        <span class="heart-four">♥</span>
    </div>

    <main class="page-shell">
        <header class="topbar">
            <div class="brand" aria-label="Warm wishes">
                <span class="brand-mark">W</span>
                <span>Warm Wishes</span>
            </div>
            <button class="music-button" id="musicButton" type="button" aria-label="Play birthday music">
                <span class="music-icon">♪</span>
                <span id="musicLabel">Music</span>
            </button>
        </header>

        <nav class="wish-picker" aria-label="Choose a wish occasion">
            <button class="wish-type-button active" type="button" data-wish-type="birthday" aria-pressed="true">
                <span aria-hidden="true">🎂</span><span>Birthday</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="anniversary" aria-pressed="false">
                <span aria-hidden="true">💍</span><span>Anniversary</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="love" aria-pressed="false">
                <span aria-hidden="true">💌</span><span>Love</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="miss-you" aria-pressed="false">
                <span aria-hidden="true">💭</span><span>Missing you</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="reach-out" aria-pressed="false">
                <span aria-hidden="true">🤝</span><span>Reach out</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="remembrance" aria-pressed="false">
                <span aria-hidden="true">🕯️</span><span>In memory</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="thank-you" aria-pressed="false">
                <span aria-hidden="true">🌷</span><span>Thank you</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="congrats" aria-pressed="false">
                <span aria-hidden="true">🏆</span><span>Congrats</span>
            </button>
            <button class="wish-type-button" type="button" data-wish-type="just-because" aria-pressed="false">
                <span aria-hidden="true">✨</span><span>Just because</span>
            </button>
        </nav>

        <section class="hero" aria-labelledby="birthdayTitle">
            <div class="balloon balloon-left" aria-hidden="true">
                <span></span>
            </div>
            <div class="balloon balloon-right" aria-hidden="true">
                <span></span>
            </div>

            <div class="hero-copy">
                <div class="eyebrow" id="wishEyebrow">
                    <span class="sparkle">✦</span>
                    <span>IT'S YOUR SPECIAL DAY</span>
                    <span class="sparkle">✦</span>
                </div>

                <h1 id="birthdayTitle"><span id="headingPrefix">Happy Birthday,</span> <span id="birthdayName">Amazing Person</span><span id="headingSuffix">!</span></h1>
                <p class="wish" id="birthdayWish">
                    May this year bring you endless reasons to smile,
                    unforgettable moments, and dreams come true.
                </p>

                <div class="wish-actions">
                    <button class="primary-button" id="celebrateButton" type="button">
                        <span id="primaryActionIcon" aria-hidden="true">🎉</span>
                        <span id="primaryActionLabel">Celebrate!</span>
                    </button>
                        <button class="secondary-button" id="editNameButton" type="button">
                        <span aria-hidden="true">✎</span>
                            Change recipient
                    </button>
                        <button class="secondary-button letter-trigger" id="letterTrigger" type="button">
                            <span aria-hidden="true">💌</span>
                            Open your letter
                        </button>
                </div>
            </div>

            <div class="cake-wrap" aria-label="Birthday cake">
                <div class="cake-glow"></div>
                <div class="cake">
                    <div class="candles">
                        <div class="candle"><i></i></div>
                        <div class="candle"><i></i></div>
                        <div class="candle"><i></i></div>
                    </div>
                    <div class="cake-top">
                        <span></span><span></span><span></span><span></span>
                    </div>
                    <div class="cake-body">
                        <div class="icing"></div>
                        <div class="cake-dots">
                            <i></i><i></i><i></i><i></i><i></i>
                        </div>
                    </div>
                    <div class="cake-base"></div>
                </div>
                <div class="cake-plate"></div>
            </div>
            <div class="occasion-art" id="occasionArt" hidden aria-hidden="true">
                <span class="occasion-art-main">💌</span>
                <span class="occasion-art-accent">♡</span>
                <span class="occasion-art-sparkle">✦</span>
            </div>
            <div class="remembrance-art" id="remembranceArt" hidden aria-label="A candle and flowers in remembrance">
                <span aria-hidden="true">🕯️</span>
                <span aria-hidden="true">🌼</span>
                <p>Always remembered, always loved</p>
            </div>
        </section>

        <section class="message-card" aria-label="A birthday message">
            <div class="message-icon" aria-hidden="true">♡</div>
            <div>
                <p class="message-label" id="messageLabel">A little wish for you</p>
                <p class="message-text" id="birthdayMessage">May every candle today glow as brightly as the happiness you bring to others.</p>
            </div>
        </section>

        <section class="personalize-section" aria-labelledby="personalizeTitle">
            <div class="section-heading">
                <span class="section-kicker">MAKE IT PERSONAL</span>
                <h2 id="personalizeTitle">Add your own special touch</h2>
                <p>Write a heartfelt wish, add favorite photos, and choose a song to make this page theirs.</p>
            </div>

            <div class="creator-grid">
                <form class="creator-card wish-editor" id="wishForm">
                    <div class="creator-card-heading">
                        <span class="creator-icon">💌</span>
                        <div>
                            <h3 id="wishEditorTitle">Your birthday wish</h3>
                            <p>Put your feelings into words.</p>
                        </div>
                    </div>
                    <label for="wishInput">Write a message for them</label>
                    <textarea id="wishInput" maxlength="400" rows="4" placeholder="Wishing you a wonderful birthday filled with laughter, love, and all your favorite things..."></textarea>
                    <div class="form-footer">
                        <span id="wishCount">0 / 400</span>
                        <button class="primary-button small-button" type="submit">Add my wish</button>
                    </div>
                    <p class="form-status" id="wishStatus" role="status"></p>
                </form>

                <div class="creator-card upload-card">
                    <div class="creator-card-heading">
                        <span class="creator-icon">📷</span>
                        <div>
                            <h3>Favorite memories</h3>
                            <p>Add up to 8 photos from your device.</p>
                        </div>
                    </div>
                    <label class="upload-control" for="photoInput">
                        <span class="upload-plus">＋</span>
                        <span><strong>Choose photos</strong><small>JPG, PNG, GIF or WEBP</small></span>
                    </label>
                    <input class="visually-hidden" id="photoInput" type="file" accept="image/*" multiple>
                    <p class="form-status" id="photoStatus" role="status">Photos stay in this browser session.</p>
                </div>

                <div class="creator-card song-card">
                    <div class="creator-card-heading">
                        <span class="creator-icon">🎵</span>
                        <div>
                            <h3>Their favorite song</h3>
                            <p>Add a song that brings back a memory.</p>
                        </div>
                    </div>
                    <label class="upload-control song-upload" for="songInput">
                        <span class="upload-plus">♫</span>
                        <span><strong>Choose an audio file</strong><small>MP3, WAV, OGG and more</small></span>
                    </label>
                    <input class="visually-hidden" id="songInput" type="file" accept="audio/*">
                    <p class="song-name" id="songName">No song added yet</p>
                    <audio id="songPlayer" controls hidden></audio>
                    <p class="form-status" id="songStatus" role="status">Choose a song file from your device to play it here.</p>
                </div>
            </div>
        </section>

        <section class="memories-section" aria-labelledby="memoriesTitle">
            <div class="section-heading compact-heading">
                <span class="section-kicker" id="snapshotsKicker">LITTLE MOMENTS, BIG SMILES</span>
                <h2 id="memoriesTitle">Birthday snapshots &amp; sweet words</h2>
                <p id="snapshotsDescription">A few little reminders of how wonderfully you make the world brighter.</p>
            </div>
            <div class="snapshot-grid" aria-label="Cute birthday quotes">
                <article class="snapshot-card snapshot-lavender">
                    <div class="snapshot-art" aria-hidden="true">
                        <span class="art-sparkle sparkle-one">✦</span>
                        <span class="art-emoji">🎂</span>
                        <span class="art-sparkle sparkle-two">✧</span>
                        <span class="art-mini">🕯️</span>
                    </div>
                    <p class="snapshot-quote">“You make every day a little more cake-worthy!”</p>
                    <span class="snapshot-label">Birthday magic</span>
                </article>
                <article class="snapshot-card snapshot-peach">
                    <div class="snapshot-art" aria-hidden="true">
                        <span class="art-sparkle sparkle-one">✧</span>
                        <span class="art-emoji">🎈</span>
                        <span class="art-sparkle sparkle-two">✦</span>
                        <span class="art-mini">🎉</span>
                    </div>
                    <p class="snapshot-quote">“Hope your year floats by full of fun and happy surprises!”</p>
                    <span class="snapshot-label">A year of joy</span>
                </article>
                <article class="snapshot-card snapshot-mint">
                    <div class="snapshot-art" aria-hidden="true">
                        <span class="art-sparkle sparkle-one">✦</span>
                        <span class="art-emoji">🌷</span>
                        <span class="art-sparkle sparkle-two">✧</span>
                        <span class="art-mini">💖</span>
                    </div>
                    <p class="snapshot-quote">“You deserve all the hugs, giggles, and good things today.”</p>
                    <span class="snapshot-label">A little love</span>
                </article>
                <article class="snapshot-card snapshot-yellow">
                    <div class="snapshot-art" aria-hidden="true">
                        <span class="art-sparkle sparkle-one">✧</span>
                        <span class="art-emoji">🎁</span>
                        <span class="art-sparkle sparkle-two">✦</span>
                        <span class="art-mini">⭐</span>
                    </div>
                    <p class="snapshot-quote">“The best gift is having someone as lovely as you around!”</p>
                    <span class="snapshot-label">Today is all yours</span>
                </article>
            </div>
            <h3 class="gallery-subtitle" id="memoryTitle">Your photos</h3>
            <div class="memory-grid" id="memoryGrid" aria-live="polite">
                <div class="memory-empty" id="memoryEmpty">
                    <span aria-hidden="true">🌷</span>
                    <p>Your favorite photos will appear here.</p>
                    <small>Add a few memories to make them smile.</small>
                </div>
            </div>
        </section>

        <section class="gifts-section" aria-labelledby="giftsTitle">
            <div class="section-heading">
                <span class="section-kicker" id="giftsKicker">A LITTLE SOMETHING FOR YOU</span>
                <h2 id="giftsTitle">Open a birthday gift</h2>
                <p id="giftDescription">Pick a little surprise, or write your own gift promise.</p>
            </div>
            <div class="gift-grid" id="giftGrid">
                <button class="gift-card" type="button" aria-expanded="false">
                    <span class="gift-emoji" aria-hidden="true">🎟️</span>
                    <span class="gift-title">A day together</span>
                    <span class="gift-hint">Tap to unwrap</span>
                    <span class="gift-reveal" hidden>One day out, doing all your favorite things — my treat!</span>
                </button>
                <button class="gift-card" type="button" aria-expanded="false">
                    <span class="gift-emoji" aria-hidden="true">🍰</span>
                    <span class="gift-title">Birthday treat</span>
                    <span class="gift-hint">Tap to unwrap</span>
                    <span class="gift-reveal" hidden>Your favorite dessert is on me. Pick the place!</span>
                </button>
                <button class="gift-card" type="button" aria-expanded="false">
                    <span class="gift-emoji" aria-hidden="true">💐</span>
                    <span class="gift-title">A big hug</span>
                    <span class="gift-hint">Tap to unwrap</span>
                    <span class="gift-reveal" hidden>Redeem this for one enormous birthday hug, whenever you need one.</span>
                </button>
            </div>

            <form class="custom-gift-form" id="giftForm">
                <label for="giftInput" id="giftInputLabel">Add your own gift promise</label>
                <div class="custom-gift-row">
                    <input id="giftInput" type="text" maxlength="100" placeholder="e.g. Movie night, your choice!" required>
                    <button class="primary-button small-button" id="giftSubmit" type="submit">＋ Add gift</button>
                </div>
                <p class="form-status" id="giftStatus" role="status"></p>
            </form>
        </section>

        <footer class="page-footer">
            <span>Made with ♡ for someone's special day</span>
            <span>Your photos and music are only used in this browser.</span>
        </footer>
    </main>

    <dialog id="nameDialog">
        <form method="dialog" id="nameForm">
            <button class="dialog-close" value="cancel" aria-label="Close">×</button>
            <div class="dialog-icon">🎂</div>
            <h2>Who is this wish for?</h2>
            <label for="nameInput">Recipient's name</label>
            <input id="nameInput" name="name" type="text" maxlength="30" placeholder="Enter a name" autocomplete="off">
            <button class="primary-button dialog-submit" value="save" type="submit">Personalize this wish</button>
        </form>
    </dialog>

    <dialog id="letterDialog" aria-labelledby="letterDialogTitle">
        <div class="letter-dialog-content">
            <button class="dialog-close" id="letterClose" type="button" aria-label="Close letter">×</button>
            <div class="letter-ribbon"><span>♡</span> A LITTLE SOMETHING, SEALED WITH LOVE <span>♡</span></div>
            <h2 id="letterDialogTitle">A letter, just for you</h2>
            <p class="letter-prompt" id="letterPrompt">Someone has a little something they'd love you to read.</p>

            <div class="envelope-scene" id="envelopeScene">
                <div class="envelope-back"></div>
                <article class="letter-paper" aria-label="Your personal letter">
                    <span class="paper-heart" aria-hidden="true">♥</span>
                    <p class="letter-recipient" id="letterRecipient">Dear Amazing Person,</p>
                    <p class="letter-body" id="letterBody"></p>
                    <p class="letter-signoff" id="letterSignoff">Sending you lots of love, always.</p>
                </article>
                <div class="envelope-pocket"></div>
                <div class="envelope-flap"></div>
                <span class="envelope-seal" aria-hidden="true">♡</span>
            </div>

            <div class="letter-actions">
                <button class="primary-button" id="openLetterButton" type="button">
                    <span aria-hidden="true">💌</span>
                    Open the letter
                </button>
                <button class="primary-button" id="letterContinueButton" type="button" hidden>
                    <span aria-hidden="true">♡</span>
                    Continue with love
                </button>
            </div>
        </div>
    </dialog>

    <script src="script.js"></script>
</body>
</html>
