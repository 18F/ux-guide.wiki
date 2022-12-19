When you create a pull request (PR) on this repository, a set of automated processes begin. One automation is building the site and testing all of its internal links for validity. This is a two-step process:

1. Links to other parts of the UX Guide are checked to ensure they start with `{{ site.baseurl }}/` instead of relying on relative URLs. This check helps ensure that all of the links in the guide will resolve correctly no matter where it is deployed.

2. Links to other parts of the UX Guide are checked to ensure that they point to pages that exist, and if the link points to a particular section of a page, that the section exists. This is to reduce the likelihood of publishing broken links.

To see the status of these tests after creating your PR, look near the bottom of the PR page. There is a section about "checks." This section includes all of the automated processes that start when a PR is created, including one labeled as "pull request / verify links (pull_request)". If the icon to the left of the check is a green checkmark, that means all of the links are valid. If the icon is a yellow circle, that means the tests are still running. If the icon is a red X, that means at least one links is invalid and should be fixed.

## How to find invalid links

To determine which links are invalid, click the "Details" link to the right of the "pull request / verify links" check. This will take you to a page detailing the steps taking during the test. By default, the step that failed will be expanded, but if not, click the right-facing caret next to the step with a red X icon to expand it. You can use the information here to determine which links need attention. There are two steps that correspond to the two-step process described earlier: "check for properly-referenced internal links" and "check for broken links."

### check for properly-reference internal links

If this section fails, it means one or more of the internal links do not begin with `{{ site.baseurl }}`. To see which pages, expand this section if it is not already expanded and look for the text `ERROR: Internal links must be prefixed with {{site.baseurl}} to work correctly with Federalist Previews. Fix the above pages.` Each line above that text will be a file path indicating a file with a link that does not begin with `{{ site.baseurl }}`. Unfortunately, this check currently does not provide any more context to help you find the invalid link.

If any of the files listed are files that you modified as part of your pull request, you will need to review those files manually. Open one of the files in your preferred editor (or directly in GitHub, from the pull request page, if you prefer) and then look for any links that start with a forward slash `/` character. To fix these links, simply add `{{ site.baseurl }}` before the slash. There may be more than one invalid link in each file, so be sure to check carefully.

### check for broken links

If this section fails, it most likely means one or more internal links either point to a page that does not exist or points to a section within a page that does not exist. To see which pages, expand this section if it is not already expanded. Unfortunately, understanding which source pages are causing the error can be difficult because this test is run on the ***built*** site, not the source.

In the output, each broken link begins with something like `* At ./_site/research/lead/index.html:384:`. Below that will be some explanation of the error to help you diagnose the problem. However, the path on the first line (e.g., `_site/research/lead/index.html`) does not exist in the source. Instead, you will need to figure out which source page produced the built page. In general, you can replace `_site` with `_pages` and replace `/index.html` with `.md` to find the right file. If that file also does not exist, you may have to search all of the source files to find one with a permalink to the built file. In the above example, you might search for `permalink: /research/lead/` (note that `_site` and `index.html` are both omitted).

## The invalid links aren't in files that I changed!

If the internal links check fails on files that are not changed as part of your pull request, then you do not need to fix them. Instead, add a comment to the pull request letting reviewers know that the tests are failing on files outside of the PR. Then, create a new issue to fix those links later. You can link directly to the test results to help future teammates find them.