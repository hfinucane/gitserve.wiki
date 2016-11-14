# Testing

One of the fun aspects of developing a git viewer is that I can use the history
of the project as a set of fixtures. This can be a little awkward- the first
commit couldn't have any tests- and there are some limitations around branches
names, but it's mostly been great.

As an illustration, run `git show d1e1ce69eea249afc4a790191d58b5694f49f0e7` in a `gitserve` checkout:

```
    commit d1e1ce69eea249afc4a790191d58b5694f49f0e7
    Author: XXX
    Date:   Wed Nov 11 20:35:59 2015 -0800

	Add test for ref+path=>file function

    diff --git a/gitserve_test.go b/gitserve_test.go
    new file mode 100644
    index 0000000..e8b2cbc
    --- /dev/null
    +++ b/gitserve_test.go
    @@ -0,0 +1,23 @@
    +package main
    +
    +import (
    +	"crypto/md5"
    +	"fmt"
    +	"testing"
    +)
    +
    +var starting_hash string = "b1dc9af6f6d8d7ce5d5a0fff1cee73ae9d44c7bb"
    +var md5_of_starting_file string = "0566ec561947146909cf40192cda39ec"
    +
    +func TestDisplayingObject(t *testing.T) {
    +	first_commit, err := get_object(starting_hash, "gitserve.go")
    +
    +	first_file_calculated_md5 := fmt.Sprintf("%x", md5.Sum(first_commit))
    +
    +	if err != nil {
    +		t.Error(err)
    +	}
    +	if first_file_calculated_md5 != md5_of_starting_file {
    +		t.Errorf("%s came back- not %s\n", first_file_calculated_md5, md5_of_starting_file)
    +	}
    +}
```

This is the second commit, and is the first test. It's a plumbing test, not a
Chrome test, so there is no HTTP path parsing involved. Git history is immutable[1],
so we can rely on the first commit staying the first commit. If we ever got some
different version of `gitserve.go`, presumably our lookup machinery is broken.

The only wrinkle is that branches are difficult to get a handle on, depending
on how you checked out the repo. Travis CI, whose free build service is so
crucial for so many projects, does a fairly shallow clone. `git show-ref` dumps
out something like this:

```
$ git show-ref
d07594b4f7e49a4662e138379824a08dcd729c1d refs/heads/travis
d07594b4f7e49a4662e138379824a08dcd729c1d refs/remotes/origin/travis
0d55a516189739e725124303260bdf172450a635 refs/tags/0.0.0.0.1
0d55a516189739e725124303260bdf172450a635 refs/tags/rooted/tags/are/tricky
0d55a516189739e725124303260bdf172450a635 refs/tags/rooted/tags/may/confuse
09e03a1a32f20813c1e23e444288975cf811721a refs/tags/tags
```

(`travis` is the current branch in this scenario). This means we can't rely on
branch names being available, or their contents. This is a weak spot in the
current testing setup.


[1]: I know, I know, maybe I should phrase it differently- git history is
     *socially* immutable, in that git clients freaks out if upstream starts editing
     history. It's still possible, because we need that to function as people in the
     world.
