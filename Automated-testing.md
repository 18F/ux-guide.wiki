When you create a pull request (PR) on this repository, a set of automated
processes begin. One automation is building the site and testing all of its
internal links for validity. There are two kinds of tests that run:

1. Links to other parts of the UX Guide are checked to ensure they start with
   `{{ site.baseurl }}/` instead of relying on relative URLs. This check helps
   ensure that all of the links in the guide will resolve correctly no matter
   where it is deployed. These tests will show up in the pull request as
   `invalid link check / no root-relative links in source`.

2. Links to other parts of the UX Guide are checked to ensure that they point to
   pages that exist, and if the link points to a particular section of a page,
   that the section exists. This is to reduce the likelihood of publishing
   broken links. These tests will show up in the pull request as
   `invalid links check / verify internal links are valid`.

To see the status of these tests after creating your PR, look near the bottom of
the PR page. There is a section about "checks." The checks could be collapsed
and you may need to find and click "Show all checks" in order to expand the
list of checks and their statuses.

This section includes all of the automated processes associated with your PR.
Each line is a separate check, and looks something like this:

> <svg class="octicon" style="stroke: green;" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path></svg>
**invalid links check / no root-relative links in source (pull_request)** [Details]()

The status icon will be one of:

- <svg class="octicon" style="stroke: green;" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M13.78 4.22a.75.75 0 010 1.06l-7.25 7.25a.75.75 0 01-1.06 0L2.22 9.28a.75.75 0 011.06-1.06L6 10.94l6.72-6.72a.75.75 0 011.06 0z"></path></svg> - the check finished successfully. For tests, this means they passed.
- <svg height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon" style="stroke: red;"><path fill-rule="evenodd" d="M3.72 3.72a.75.75 0 011.06 0L8 6.94l3.22-3.22a.75.75 0 111.06 1.06L9.06 8l3.22 3.22a.75.75 0 11-1.06 1.06L8 9.06l-3.22 3.22a.75.75 0 01-1.06-1.06L6.94 8 3.72 4.78a.75.75 0 010-1.06z"></path>
</svg> - the check finished unsuccessfully. For tests, this means something has failed.
- <svg class="octicon" style="color: #bf8700;" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M8 4a4 4 0 100 8 4 4 0 000-8z"></path></svg> - the check has not yet finished

## My tests failed! Now what?

### Check for properly-reference internal links

If the `invalid link checks / no root-relative links in source` check fails,
that means there are root-relative links somewhere in the source HTML or
Markdown files. A root-relative link is one that begins with `/`. These links
should be prefixed with `{{ site.baseurl }}` instead.

To find the errors, from the pull request, click the `Files changed` tab near
the top. The errors will be shown in the right side of the files viewer,
embedded in the file directly next to the error:

![A screenshot of a GitHub file diff view. It shows a "before" view in light red and an "after" view in light green. Below the code is a callout box with a white background and a red left border. Inside the box is text that reads, "Check failure on line 20 in _pages/our-approach/defining-design.md. Internal link begins with /, but should begin with {{ site.baseurl }}/](images/root-relative-link-error.png)

The easiest way to fix these errors is to click the small `+` sign next to the
line where the error occurred. This will open a comment box. At the top of the
comment box is a small icon that looks like a piece of paper with a `+` and `-`
sign on it. Clicking this button will insert a "suggestion" into the comment
box. By default, the suggestion is the line you clicked on. Now you can edit the
suggestion in the comment box to add `{{ site.baseurl }}` at the beginning of
the invalid link.

Once you have corrected the link, click the "Add single comment" button to save
your comment. It will immediately show up as a comment in the file viewer. In
the new comment, you can click the "Commit suggestion" button to immediately
update your pull request with the change you just suggested. If you have
multiple links to fix, you can also click the "Add suggestion to batch" button
to commit them all at once. If you use batched suggestions, a button will
appear at the top of the file page that says "Commit suggestions." You can click
that button when you have accepted all of your suggested fixes.

### Check for broken internal links

If this section fails, it most likely means one or more internal links either
point to a page that does not exist or points to a section within a page that
does not exist. To see which pages, expand this section if it is not already
expanded. Unfortunately, understanding which source pages are causing the error
can be difficult because this test is run on the ***built*** site, not the
source.

In the output, each broken link begins with something like
`* At ./_site/research/lead/index.html:384:`. Below that will be some
explanation of the error to help you diagnose the problem. However, the path on
the first line (e.g., `_site/research/lead/index.html`) does not exist in the
source. Instead, you will need to figure out which source page produced the
built page. In general, you can replace `_site` with `_pages` and replace
`/index.html` with `.md` to find the right file. If that file also does not
exist, you may have to search all of the source files to find one with a
permalink to the built file. In the above example, you might search for
`permalink: /research/lead/` (note that `_site` and `index.html` are both
omitted).

## The invalid links aren't in files that I changed!

If the internal links check fails on files that are not changed as part of your
pull request, then you do not need to fix them. Instead, add a comment to the
pull request letting reviewers know that the tests are failing on files outside
of the PR. Then, create a new issue to fix those links later. You can link
directly to the test results to help future teammates find them.



---


## How to find invalid links

To determine which links are invalid, click the "Details" link to the right of
the "pull request / verify links" check. This will take you to a page detailing
the steps taking during the test. By default, the step that failed will be
expanded, but if not, click the right-facing caret next to the step with a red X
icon to expand it. You can use the information here to determine which links
need attention. There are two steps that correspond to the two-step process
described earlier: "check for properly-referenced internal links" and "check for
broken links."