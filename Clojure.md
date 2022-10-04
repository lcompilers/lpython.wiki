# Install (console)


How to get Clojure working (works on Apple M1 also):
Install [Leiningen](https://leiningen.org/):


```
cd ~/bin
curl -O https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein
chmod +x lein
```


Make sure your `~/bin` directory is in your `$PATH`.


Create a test project and run tests:


```
conda create -n clj openjdk
conda activate clj
lein new test1
cd test1
lein test
```


The last command should print:


```console
$ lein test

lein test test1.core-test

lein test :only test1.core-test/a-test

FAIL in (a-test) (core_test.clj:7)
FIXME, I fail.
expected: (= 0 1)
  actual: (not (= 0 1))

Ran 1 tests containing 1 assertions.
1 failures, 0 errors.
Tests failed.
```


# Install (jupyter lab)


Assume you have done the above (console install)


Navigate somewhere convenient for GitHub repos. I use `~/Documents/GitHub`.


Fetch this repo (you probably alread did, but just in case you didn't):

<!-- #raw -->
git clone https://github.com/lcompilers/lpython.wiki.git
cd lpython.wiki
<!-- #endraw -->

Make a conda or python environment. Here's what I did:

<!-- #raw -->
pushd ~/Documents/GitHub/lpython.wiki
python -m venv clj-venv
source ./clj-venv/bin/activate
pip install jupyter
pip install jupytext
pip install jupyterlab
<!-- #endraw -->

Get clojupyter:

<!-- #raw -->
git clone https://github.com/clojupyter/clojupyter.git
cd clojupyter
git checkout 0.3.6
make install
<!-- #endraw -->

Run jupyter lab:


jupyter lab .


In the directory navigation tree to the left of the main work pane, open this markdown file as a jupytext notebook (control-click the name "Clojure.md" and follow the picture below):


![image.png](attachment:08a8c84c-7330-413e-8406-d9aabd51ff2a.png)


When Jupyter Lab asks you for a kernel, pick "Clojupyter 0.3.6":


![image.png](attachment:58c34ae2-3c2c-4e25-9f4d-42196d5497ed.png)


Make sure the following cell works (Shift-Enter with the cursor inside):

```python
(= 42 (* 6 7))
```

# Documentation


* https://github.com/technomancy/leiningen/blob/stable/doc/TUTORIAL.md
* https://clojure.org/guides
* https://clojure.org/reference

```python

```

```python

```

```python

```
