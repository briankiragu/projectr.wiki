# Technologies Used

In this project, we use several technologies to deliver our service. A combination of front-end and back-end tools make the world go round!

---

## Front-End

### [SolidJS](https://www.solidjs.com/)

A front-end framework that is very similar to ReactJS. Why did
we choose this? SolidJS is very fast, small and easy-to-learn. See this [article](https://dev.to/ryansolid/why-solidjs-do-we-need-another-js-ui-library-1mdc).

### [TailwindCSS](https://tailwindcss.com/)

A UI library that removes the need for custom CSS. It does this by providing
responsive HMTL classes that accommodate almost any styling you'd like to apply. An added advantage is that it is _tree-shakable_ resulting in a small
bundle size.

---

## Back-end

### [MySQL](https://dev.mysql.com/doc/refman/8.0/en/tutorial.html/)

MySQL is the database used to save all our data.

### [Directus](https://directus.io/)

Directus is a open-source headless CMS. We use it as our admin section.

### [Meilisearch](https://www.meilisearch.com/docs/)

A key functionality of this project is that ability to rapidly search for a
track in our database by title, lyrics, or author. Since users can make
mistakes, we use Meilisearch to provide quick and reliable fuzzy search.

### [Meilisync](https://github.com/long2ice/meilisync/)

Our users, through Directus (our admin section), save data to MySQL
(our database). However, users search the data in Meilisearch
(our search API). Meilisync is in charge of keeping the data in MySQL
in sync with the data being searched in Meilisearch.
