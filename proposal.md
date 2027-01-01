# Dot Bookstore Overhaul Proposal

By Muhammed El-Dahshoury · 2027-01-01

## 1. Today's site

Right now, the site is just old HTML pages edited by hand. It loads slowly on phones because of a huge hero image (2.4 MB), some text is hard to read, images are missing alt text, and it uses HTTP with no meta description.

## 2. Lighthouse audit

![Lighthouse scores](images/lighthouse-before.png)

| Category       | Score       | What I found                                  | How I'll fix it                               |
| :------------- | :---------- | :-------------------------------------------- | :-------------------------------------------- |
| Performance    | 1/1 (local) | Tested locally; old site has a big hero image | Compress the hero image & test live on mobile |
| Accessibility  | 10/10       | Passed local checks                           | Keep good contrast & alt text for all images  |
| Best Practices | 4/4         | Passed local checks                           | Make sure the live site uses HTTPS            |
| SEO            | 4/5         | Missing one SEO check                         | Add a clear meta description                  |

## 3. Goals

- Mobile Performance **90+**
- Accessibility **95+**
- Best Practices & SEO **95+**

## 4. Proposed site

- **About page:** Static (HTML/CSS on GitHub Pages) because it rarely changes.
- **Book catalogue & Notify me form:** Full-stack (API + database) so people can search books and save their email when a book is out of stock.

## 5. Tools

HTML, CSS, JavaScript, a simple API (tested with Postman), a database, Git/GitHub Pages, and Lighthouse.

## 6. Plan

1. Fix the basics first (HTTPS, smaller images, contrast, alt text, SEO).
2. Build the books API and database for search.
3. Add the "Notify me" form and test everything.

## 7. How we work

I keep `main` clean, make a new branch for my changes, open a Pull Request, get a quick review and fix any comments, then merge into `main`.

## 8. Risks

- **API goes down:** I'll test inputs and endpoints in Postman and show a clear error message.
- **Merge conflicts:** Keep branches small and pull from `main` often.

## Part A answers

1. A static site is best for the About page since it's simple and fast on GitHub Pages. For the catalogue search and the "Notify me" form, we need a full-stack setup with an API and database to handle updates and save user data.
2. The biggest issues on the old site are the 2.4 MB hero image (makes phone users wait 7.8 s), low contrast and missing alt text (hard for some users to read), and HTTP (not secure). I'll fix them by compressing the image, fixing colors and alt text, and switching to HTTPS.
3. First we fix the static site and HTTPS so users have a fast, safe page right away. Second we build the catalogue API and database, and third we add the "Notify me" form. Using branches, Pull Requests, and reviews on GitHub keeps everyone's work safe so nothing gets lost.
