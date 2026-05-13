<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Author Spotlight: Alison Bellringer — The Wolf Cub | The Literary Lounge FM</title>
    <meta name="description" content="Featured author spotlight on Alison Bellringer, author of The Wolf Cub. An interview exploring inspiration, themes, and the creative process behind this heartwarming middle-grade novel.">
    <style>
        :root {
            --primary: #2c3e50;
            --accent: #8b6914;
            --warm: #f5f1eb;
            --text: #333;
            --light-text: #666;
            --border: #e0d5c5;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Georgia', 'Times New Roman', serif;
            line-height: 1.7;
            color: var(--text);
            background: #fff;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }
        /* Header Badge */
        .spotlight-badge {
            background: var(--primary);
            color: #fff;
            text-align: center;
            padding: 12px;
            font-size: 0.85rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            font-family: 'Helvetica Neue', Arial, sans-serif;
        }
        /* Hero Section */
        .hero {
            background: var(--warm);
            padding: 50px 0 40px;
            text-align: center;
            border-bottom: 1px solid var(--border);
        }
        .book-cover {
            width: 280px;
            max-width: 90%;
            border-radius: 4px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.15);
            margin-bottom: 25px;
        }
        .hero h1 {
            font-size: 2.2rem;
            color: var(--primary);
            margin-bottom: 8px;
            font-weight: 400;
        }
        .hero .author-name {
            font-size: 1.3rem;
            color: var(--accent);
            font-style: italic;
            margin-bottom: 20px;
        }
        .hero .tagline {
            font-size: 1.05rem;
            color: var(--light-text);
            max-width: 600px;
            margin: 0 auto;
            font-style: italic;
        }
        /* Purchase Buttons */
        .purchase-bar {
            background: #fff;
            padding: 25px 0;
            text-align: center;
            border-bottom: 1px solid var(--border);
        }
        .btn {
            display: inline-block;
            padding: 12px 28px;
            margin: 5px;
            border-radius: 3px;
            text-decoration: none;
            font-family: 'Helvetica Neue', Arial, sans-serif;
            font-size: 0.9rem;
            letter-spacing: 0.5px;
            transition: all 0.2s;
        }
        .btn-primary {
            background: var(--accent);
            color: #fff;
        }
        .btn-primary:hover { background: #6b5010; }
        .btn-secondary {
            background: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
        }
        .btn-secondary:hover { background: var(--primary); color: #fff; }
        /* Content Sections */
        .section {
            padding: 45px 0;
            border-bottom: 1px solid var(--border);
        }
        .section:last-child { border-bottom: none; }
        .section-title {
            font-size: 1.5rem;
            color: var(--primary);
            margin-bottom: 25px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--accent);
            display: inline-block;
        }
        /* About the Book */
        .book-description {
            font-size: 1.05rem;
            margin-bottom: 25px;
        }
        .trailer-box {
            background: var(--warm);
            padding: 20px;
            border-radius: 4px;
            text-align: center;
            margin: 25px 0;
        }
        .trailer-box a {
            color: var(--accent);
            font-weight: bold;
            text-decoration: none;
        }
        .trailer-box a:hover { text-decoration: underline; }
        /* Themes */
        .themes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        .theme-card {
            background: var(--warm);
            padding: 20px;
            border-radius: 4px;
            border-left: 3px solid var(--accent);
        }
        .theme-card h4 {
            color: var(--primary);
            margin-bottom: 8px;
            font-size: 1rem;
        }
        .theme-card p {
            font-size: 0.95rem;
            color: var(--light-text);
        }
        /* Awards */
        .awards-list {
            list-style: none;
        }
        .awards-list li {
            padding: 12px 0;
            border-bottom: 1px dashed var(--border);
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .awards-list li:last-child { border-bottom: none; }
        .award-badge {
            background: var(--accent);
            color: #fff;
            padding: 4px 10px;
            border-radius: 3px;
            font-size: 0.75rem;
            font-family: 'Helvetica Neue', Arial, sans-serif;
            white-space: nowrap;
        }
        .awards-list a {
            color: var(--text);
            text-decoration: none;
        }
        .awards-list a:hover { color: var(--accent); text-decoration: underline; }
        /* Author Bio */
        .author-section {
            background: var(--warm);
        }
        .author-header {
            display: flex;
            align-items: center;
            gap: 25px;
            margin-bottom: 25px;
            flex-wrap: wrap;
        }
        .author-photo {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--accent);
        }
        .author-header-text h2 {
            font-size: 1.8rem;
            color: var(--primary);
            margin-bottom: 5px;
        }
        .author-header-text p {
            color: var(--light-text);
            font-style: italic;
        }
        .bio-text {
            font-size: 1.02rem;
            margin-bottom: 20px;
        }
        .author-links {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            margin-top: 15px;
        }
        .author-links a {
            color: var(--accent);
            text-decoration: none;
            font-size: 0.95rem;
        }
        .author-links a:hover { text-decoration: underline; }
        /* Q&A */
        .qa-item {
            margin-bottom: 35px;
        }
        .question {
            font-size: 1.15rem;
            color: var(--primary);
            font-weight: bold;
            margin-bottom: 12px;
            padding-left: 20px;
            border-left: 3px solid var(--accent);
        }
        .answer {
            font-size: 1.02rem;
            padding-left: 23px;
            color: var(--text);
        }
        .pull-quote {
            background: var(--warm);
            border-left: 4px solid var(--accent);
            padding: 20px 25px;
            margin: 20px 0;
            font-style: italic;
            font-size: 1.1rem;
            color: var(--primary);
        }
        /* Footer */
        .page-footer {
            background: var(--primary);
            color: #fff;
            text-align: center;
            padding: 40px 20px;
        }
        .page-footer p {
            font-size: 0.9rem;
            opacity: 0.8;
            margin-bottom: 10px;
        }
        .page-footer a {
            color: #d4a843;
            text-decoration: none;
        }
        /* Responsive */
        @media (max-width: 600px) {
            .hero h1 { font-size: 1.6rem; }
            .hero .author-name { font-size: 1.1rem; }
            .author-header { justify-content: center; text-align: center; }
            .question { font-size: 1.05rem; }
            .btn { display: block; margin: 8px auto; max-width: 280px; }
        }
    </style>
</head>
<body>

    <div class="spotlight-badge">Featured Author Spotlight — The Literary Lounge FM</div>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <!-- Replace with actual book cover image -->
            <img src="[BOOK_COVER_IMAGE_URL]" alt="The Wolf Cub by Alison Bellringer" class="book-cover">
            <h1>The Wolf Cub</h1>
            <p class="author-name">by Alison Bellringer</p>
            <p class="tagline">"A heartwarming tale of kindness, compassion, and the unbreakable bond between a boy and his wolf — reminding us never to judge by appearances."</p>
        </div>
    </section>

    <!-- Purchase Bar -->
    <div class="purchase-bar">
        <div class="container">
            <a href="https://www.amazon.com/Wolf-Cub-Alison-Bellringer-ebook/dp/B0CZ88D7JC" class="btn btn-primary" target="_blank">Buy on Amazon</a>
            <a href="https://www.goodreads.com/book/show/207994225-the-wolf-cub" class="btn btn-secondary" target="_blank">Goodreads</a>
            <a href="https://www.youtube.com/watch?v=aVUpUgjf9yU" class="btn btn-secondary" target="_blank">Watch Trailer</a>
        </div>
    </div>

    <!-- About the Book -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">About the Book</h2>
            <p class="book-description">
                Lewis lives with his mother in a small cottage which backs onto a vast forest. Too young and poor to join any classes at the village school, the cheerful little boy instead makes friends with all the local animals, so he isn't too lonely while his mother is busy scrambling about to put food on the table. But Lewis instinctively longs for a special companion, and looking after a timid wolf cub might be just the answer he's looking for. But as the wild animal grows stronger, some of the villagers are less than pleased and Lewis begins to fear the loyal creature will meet the same fatal death as its wounded mother. Modeling kindness and compassion on every page, this book seeks to teach readers about the respectful treatment of those around them while also helping them learn not to judge others merely by appearances.
            </p>

            <div class="trailer-box">
                <p>📺 <a href="https://www.youtube.com/watch?v=aVUpUgjf9yU" target="_blank">Watch the Official Book Trailer on YouTube</a></p>
            </div>

            <h3 style="margin-top: 30px; margin-bottom: 15px; color: var(--primary);">Discussion Themes & Message</h3>
            <p class="book-description">
                This is a great resource for parents, teachers, and educators to read alongside younger audiences — the book is both educational and heartfelt. Key themes include caring for others and not judging by appearances, all while challenging reader vocabulary in an engaging and age-appropriate manner. Most suited for those who enjoy emotional or character-driven stories rather than being dependent on a lot of fast-paced action. Reviewers have likened it to <em>Charlotte's Web</em> and <em>The Fox and the Hound</em>.
            </p>

            <div class="themes-grid">
                <div class="theme-card">
                    <h4>🤝 Kindness & Compassion</h4>
                    <p>Modeling respectful treatment of all living creatures, no matter how they appear.</p>
                </div>
                <div class="theme-card">
                    <h4>🐺 Challenging Prejudice</h4>
                    <p>Learning not to judge by appearances — even wolves deserve a fair chance.</p>
                </div>
                <div class="theme-card">
                    <h4>🌿 Nature & Friendship</h4>
                    <p>The healing power of the natural world and the bonds we form with animals.</p>
                </div>
                <div class="theme-card">
                    <h4>📚 Educational Value</h4>
                    <p>Expanding vocabulary and encouraging deeper classroom discussion.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Awards -->
    <section class="section" style="background: #fafafa;">
        <div class="container">
            <h2 class="section-title">Awards & Recognition</h2>
            <ul class="awards-list">
                <li>
                    <span class="award-badge">Silver</span>
                    <a href="https://store.momschoiceawards.com/product/16589" target="_blank">Mom's Choice Awards — Silver Recipient</a>
                </li>
                <li>
                    <span class="award-badge">2nd Place</span>
                    <a href="https://www.storymonstersbookawards.com/royal-dragonfly-winners/royal-2024" target="_blank">Royal Dragonfly Book Awards — 2nd Place (Education & Coffee Table/Gift Books)</a>
                </li>
                <li>
                    <span class="award-badge">Honorable Mention</span>
                    <a href="https://www.storymonstersbookawards.com/royal-dragonfly-winners/royal-2024" target="_blank">Royal Dragonfly Book Awards — Best Cover Design, Children's Chapter Books, Middle-Grade Fiction, Animals/Pets</a>
                </li>
                <li>
                    <span class="award-badge">Bronze</span>
                    <a href="https://moonbeamawards.com/blog/2025-medalists-categories-26-42-ebook" target="_blank">Moonbeam Book Awards — Bronze Medal (EBook Pre-Teen Fiction)</a>
                </li>
            </ul>
        </div>
    </section>

    <!-- Author Bio -->
    <section class="section author-section">
        <div class="container">
            <h2 class="section-title">About the Author</h2>
            <div class="author-header">
                <!-- Replace with actual author photo -->
                <img src="[AUTHOR_PHOTO_URL]" alt="Alison Bellringer" class="author-photo">
                <div class="author-header-text">
                    <h2>Alison Bellringer</h2>
                    <p>Children's Author | Animal Lover | Musician | Photographer</p>
                </div>
            </div>
            <p class="bio-text">
                Alison has been writing short stories to share with friends and family for many years and always enjoys exploring her creativity when putting pen to paper, so she is excited to have the opportunity to share her love of writing with others. Alison grew up around dogs, first Mila and then Smoky, who each went on many wonderful adventures and lived to a good old age, and she especially loves including "man's best friend" or some other favorite animal throughout most of her stories.
            </p>
            <p class="bio-text">
                Alison has been playing trombone since about 2010, euphonium from mid-2019, and always likes getting together with a few friends to "make a joyful noise" sharing music. Alison also enjoys a bit of freelance photography when she gets the chance, especially if it involves taking pictures of sunsets.
            </p>
            <p class="bio-text">
                Both <em>The Bronson Escapades</em> and <em>The Wolf Cub</em> are Silver Recipients of the Mom's Choice Awards® honorary seal of excellence, with the latter being a 2nd place winner in the 2024 Royal Dragonfly Book Awards in both the "Education" and "Coffee Table & Gift Books" categories. More recently, <em>The Wolf Cub</em> received a Bronze Medal in the "EBook Pre-Teen Fiction" category in the 2025 Moonbeam Book Awards. In 2026, <em>The Horses of Saddlers Ranch: Cloud</em> was named a Distinguished Favorite in the Independent Press Awards in the "Middle-Grade" category.
            </p>
            <div class="author-links">
                <a href="https://www.alisonbellringerauthor.com/" target="_blank">🌐 Official Website</a>
                <a href="https://www.facebook.com/profile.php?id=61564826494439" target="_blank">📘 Facebook</a>
                <a href="https://www.goodreads.com/book/show/207994225-the-wolf-cub" target="_blank">📚 Goodreads</a>
                <a href="https://laurasbooksandblogs.com/alison-bellringer-author-interview/" target="_blank">🎤 Previous Interview</a>
            </div>
        </div>
    </section>

    <!-- The Interview -->
    <section class="section">
        <div class="container">
            <h2 class="section-title">The Interview</h2>
            <p style="color: var(--light-text); margin-bottom: 30px; font-style: italic;">A written Q&A with Alison Bellringer on the inspiration, craft, and heart behind <em>The Wolf Cub</em>.</p>

            <div class="qa-item">
                <p class="question">What inspired you to write <em>The Wolf Cub</em>?</p>
                <div class="answer">
                    <p>I always enjoy writing about different animals and exploring the various bonds that can form between humans and their pets, or other wildlife, especially the unique roles children often play in this fascinating dynamic. The subject of not judging others merely by appearances is a key topic contained within the pages of this book, which is also one of the things that led me to choosing a wolf to be Lewis' principal animal companion – a creature often defined as "bad" by those with preconceived views, rather than people generally allowing the actions of any individual animal to speak for itself. In crafting <em>The Wolf Cub</em>, I had the prime opportunity and ability to make this distinction by introducing readers to the idea that not all wolves actually deserve this ill-fitting label and in time some of them may indeed become the most trustworthy and lovable companions that a lonely little boy could ever hope for.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">Can you tell readers a little about Lewis and the world he inhabits?</p>
                <div class="answer">
                    <p>Written for a middle-grade or pre-teen age group, Lewis is a curious and inquisitive little boy who longs to learn everything he can about everything around him. He always enjoys observing the villagers as they go about their daily work, but with a comparatively shy nature, Lewis prefers the company of animals, and much of his limited knowledge is absorbed simply by watching the routine habits of these creatures. Kind at heart, there is no question that a lonely wolf cub will receive the best care under his guidance, although not everyone feels the same way about this arrangement and Lewis needs to navigate all this new information while also challenging the preconceptions of others who do not see Blue Merle as simply as he does.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">Nature and atmosphere play a strong role in your storytelling. Was this intentional from the beginning?</p>
                <div class="answer">
                    <p>Quite likely. With my apparent love for animals and nature, it is only logical that this would greatly influence the way I write, and I have always preferred the slice-of-life approach with a strong foundation in realism rather than completely made-up worlds — also, there is no shortage of inspiration to turn the everyday, ordinary moments into something real and relatable for readers if nature is one of the key starting points.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">What themes or messages did you hope young readers and families would take away from the book?</p>
                <div class="answer">
                    <p>A greater depth of understanding and respect for those around them, including the reinforcement of moral values such as showing kindness, empathy, and caring for the environment – even the smallest decisions or acts of compassion for someone in need can end up making a huge difference and sometimes that's all it takes for readers to help change the world. The slice-of-life approach based on realism rather than fantasy is meant to encourage deeper discussion both in and out of the classroom, and I know several school-teachers who have really enjoyed how carefully these subtle lessons have been intricately woven throughout the book, inciting a more meaningful experience with their reading.</p>
                    <div class="pull-quote">"Even the smallest decisions or acts of compassion for someone in need can end up making a huge difference."</div>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">What was the most rewarding part of writing this story?</p>
                <div class="answer">
                    <p>First off, my favorite part is seeing how everything comes together in the final stages – right from the original concept to the polished manuscript/printed book at the end – and being able to appreciate all the time and effort that was put into crafting the whole story. And one of the most rewarding aspects is being able to connect with the readers who truly resonate with the themes and underlying messages that I am trying to convey.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">Did any real-life experiences or memories influence the narrative?</p>
                <div class="answer">
                    <p>None of these characters or situations were truly inspired by any personal experience or first-hand knowledge. Rather, they are the unconscious result of having compiled an array of second-hand information, through reading or general observation, over a significant period of time.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">How would you describe your writing process?</p>
                <div class="answer">
                    <p>This is always a difficult question for me to answer, as I don't really have any set process I always adhere to. Ideas quite literary just pop into my head from seemingly nowhere and then spill out onto the page! The art of creative writing has been a very natural, expressive outlet for me for a long time, starting from quite a young age, and I usually prefer to go with the flow and let the story come together by itself, rather than following any predetermined plan or prior thought. I have been doing this for over twenty years now, and almost every one of my acquaintances would probably be able to tell you that I am an extremely passionate children's author who values genuine reader engagement and friend/family support far more than widespread accolades.</p>
                    <div class="pull-quote">"Ideas quite literally just pop into my head from seemingly nowhere and then spill out onto the page!"</div>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">Are there any authors or storytellers who have inspired your work?</p>
                <div class="answer">
                    <p>Not specifically. I was an avid reader from an early age and was homeschooled using a very literacy-based program, so I was exposed to a huge range of different authors and writing styles during that time. However, other readers and reviewers have likened my work to a number of different authors who have written similar works, including Enid Blyton, Stacy Gregg, Lauren Brooke, and Pippa Funnell.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">What do you hope readers feel after finishing <em>The Wolf Cub</em>?</p>
                <div class="answer">
                    <p><em>The Wolf Cub</em> is meant to feel nostalgic and heartwarming for more mature readers, while younger readers are more likely to enjoy the underlying sense of childhood exploration and wonder as they interact with the world around them. In both cases, I hope whoever reads this book will leave feeling inspired and eager to approach life with a refreshed outlook on what really matters, and that the true beauty of nature goes far beyond what may only be apparent from the surface.</p>
                </div>
            </div>

            <div class="qa-item">
                <p class="question">Are you currently working on any future projects you can share with us?</p>
                <div class="answer">
                    <p>Yes, definitely! I am in the middle of a series aptly titled <em>The Horses of Saddlers Ranch</em>. It is my take on the classic "horse-loving/pony-mad teenager" concept, following the lives of three friends navigating various challenges during the more widely-known, confusing coming-of-age years. The series is grounded in realism rather than fantasy, and centers around themes such as growing responsibility, teamwork, caring for animals, second chances, and tackling difficult or unexpected situations with sensibility and deeper understanding. Book Five is set for release at the end of May, with the first four instalments already available.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="page-footer">
        <div class="container">
            <p><strong>The Literary Lounge FM</strong></p>
            <p>Spotlighting engaging and meaningful stories from authors around the world.</p>
            <p style="margin-top: 15px;">This feature was published in May 2026.</p>
            <p style="margin-top: 10px; font-size: 0.8rem; opacity: 0.6;">Interested in being featured? <a href="mailto:ezekielwalkerhost@gmail.com">Get in touch</a></p>
        </div>
    </footer>

</body>
</html><img width="1672" height="2727" alt="1001042015" src="https://github.com/user-attachments/assets/90b870f7-8151-4809-b5fb-e9e03b795436" />
<img width="1836" height="3264" alt="1001042014" src="https://github.com/user-attachments/assets/1d0a73b6-9d2b-404e-b98b-9d9c40fc976f" />

![1001042014](https://github.com/user-attachments/assets/668a4235-e53f-4d58-b001-2e72218fa236)
