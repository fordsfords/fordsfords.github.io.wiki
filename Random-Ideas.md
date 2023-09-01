# Random ideas to do someday.

* [[Shell Message Queue]]

## Knowledge base thoughts.

This assumes that you have a team of engineers who would want to add and edit KB articles, and it should be under some kind of source control.

* Does it need /version/ control? I don't think so. Certainly, the whole KB is not versioned. One article might be versioned (v0.9, v1.1, v2.0), but really how necessary is that? With s/w it is necessary b/c if somebody has a problem, we need to be able to ask them what version it is so we can bring up the state of the source tree as of that version. But I can't think of an analog for KB articles. I guess a KB article could have some sample code associated with it, so an article version still might be useful, but better that the code itself have a version. I would prefer real code (i.e. modules, not fragments) be as separate files in a repo. So I don't think it needs version control, other than being able to get at earlier versions of an article (history).

* Do you want it crawled by search engines? If so, it can't be in the wiki. Github wikis are not crawled except under certain circumstances that I'm not likely to ever meet. So forget the wiki for anything you want searchable.

* Note that .md files are not rendered in gh-pages. If you want it in markdown, it needs to be in a repo.