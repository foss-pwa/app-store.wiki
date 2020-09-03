## When fork an app?
Note: Before fork an app, contact the developer for solving problem.
### The app contains non-free source code
For example:
  * Non free analytics, like google analytics.
  * Non free javascript for advertisement.
  * Non free library for charts, graphics, ...
### The app has antifeatures that can easily solved
Like `nfassets`, `advertisement`, ... (See [[antifeatures]]).

### The app is unmaintained

## How fork an app?

1. Fork the source code.
2. Create folder `fosspwa`.
3. Create file `fosspwa/README.md` and write in it:
    * Reason of forking
    * Changes maded (if it is non trivial)
4. Create a javascript file that build the static site in `fosspwa/build.mjs`
5. Configure CI to build and publish on every commit.
    * In case of github repository, to github pages.
    * In case of other places, to netlify.
