Currently we use Github Pages to implement our Aha wiki. But what if
we used the native Github Wiki mechanism instead? Below are some of
the tradeoffs, as I see them. Also, I have prepared prototypes so you
can compare our docs as
* [wiki version](https://github.com/StanfordAHA/aha/wiki) or
* pages version
[(source files)](https://github.com/StanfordAHA/aha-wiki-page)
[(rendered pages)](https://stanfordaha.github.io/aha-wiki-page).

<table>
  <tr><th>Wiki</th><th>Pages</th></tr>
  <tr>
    <td>Can edit and preview directly in github GUI via "wiki" tab in `aha` repo</td>
    <td>Can edit and preview directly in github GUI as files in `_pages/` subdirectory of `aha-wikipages` repo</td>
  <tr/>
  <tr>
    <td>When editing online, "save page" immediately takes you to updated wiki</td>
    <td>Yeah, not so much</td>
  <tr/>
  <tr>
    <td>Can edit locally but cannot preview online until pages are pushed to master</td>
    <td>Same</td>
  <tr/>
  <tr>
    <td>Resides in a separate but linked repo, reachable via "wiki" tab of the main `aha` repo</td>
    <td>Resides in a separate repo, else every update would also impact main repo</td>
  <tr/>
  <tr>
    <td>While browsing wiki, if you see a page you want to update, simply click "edit" button and do it</td>
    <td>While browsing wiki, if you see a page you want to update, it's a whole deal</td>
  <tr/>
  <tr>
    <td>Pages are pure markdown</td>
    <td>Each page needs a special header with metadata such as "title," "author," "layout," etc.</td>
  <tr/>
  <tr>
    <td>Can generate custom navigation sidebar e.g. <a href=https://github.com/adriantanasa/github-wiki-sidebar>adriantanasa/github-wiki-sidebar</a>, <a href=https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki>creating-a-footer-or-sidebar-for-your-wiki</a></td>
    <td>Can probably generate custom sidebar but I don't know how (haven't looked actually)</td>
  <tr/>
  <tr>
    <td>Source files and wiki accessible via same url <a href=https://github.com/StanfordAHA/aha/wiki>https://github.com/StanfordAHA/aha/wiki</a>
    <td>Source files and wiki are separate urls<br/>
        <a href=https://github.com/StanfordAHA/aha-wiki-page>https://github.com/StanfordAHA/aha-wiki-page</a>,<br/>
        <a href=https://stanfordaha.github.io/aha-wiki-page>https://stanfordaha.github.io/aha-wiki-page</a>
    </td>
  <tr/>
  <tr>
    <td>Source file changes appear to update wiki immediately</td>
    <td>Sometimes it takes a minute for source file changes to propagate to the wiki (Pages) site</td>
  <tr/>
<table/>


