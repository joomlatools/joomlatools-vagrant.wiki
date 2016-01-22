## Working on the dashboard layout

If you just want to edit the styling of the dashboard files, it can be too complicated and time consuming to provision the box from scratch and set up the required symbolic links. Clone the repository into your www directory instead and edit from there. The paths are hardcoded into the dashboard index.php so everything works.

## Steps

* Setup the [[url:https://github.com/joomlatools/joomla-vagrant|joomla-vagrant]] box if you haven't already
* Go to the www directory on your host computer (from inside the directory where you ran *vagrant up*):
    <pre><code>cd www</code></pre>
* Clone the entire repository:
    <pre><code>git clone git@github.com:joomlatools/joomla-vagrant.git</code></pre>
* Browse to the cloned dashboard file at [joomla.box/joomla-vagrant/puppet/modules/scripts/files/scripts/dashboard/](http://joomla.box/joomla-vagrant/puppet/modules/scripts/files/scripts/dashboard/)
* You can find all the dashboard related files in this directory:
    <pre><code>cd joomla-vagrant/puppet/modules/scripts/files/scripts/dashboard/</code></pre>

When done, simply commit and push again. The changes will be included automatically on the next build.

If you want to *replace* the actual box's dashboard