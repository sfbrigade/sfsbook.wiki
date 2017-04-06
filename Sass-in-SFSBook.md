To keep ruby/sass dependencies out of the repo, we've setup a parallel repo, sfsbook-sass.  To setup:
* Setup sfsbook as normal in ~/go/src/github.com/sfbrigade/sfsbook
* Install Ruby per you operating system instructions
* setup sfsbook-sass in ~/go/src/github.com/sfbrigade/sfsbook-sass
* `cd ~/go/src/github.com/sfbrigade1`
* install Sass: `sudo gem install sass`
* run `sass --watch . ../sfsbook/site/css`
