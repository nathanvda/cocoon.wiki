# Cocoon trouble shooting stuff ...

_break down of document..._

* List of common issues for Cocoon
  *  List of subclasses of these problems - for the intermediate users to jump ahead
* How to work the process to trouble shoot for Cocoon

_...end the break down, begin the document_

### Entries not saving - also known as "Mass assignment protection"

There are mass assignment checks in rails.  Rails 4 & 5 use Strong Parameters.  Older versions of Rails used `attr_accessible`.

_How to recognize_

* Your project is in Rails 3 or newer.
* You might have accidently used a guide for an older version of Rails (pre-2014 date normally, but the gem was available 2012)
* Your Jquery stuff (dynamic forms and effects, etc) work, looks pretty & return in console
* See main guide for trouble shooting this type of issue - https://github.com/nathanvda/cocoon#strong-parameters-gotcha
* Official edge guide from Rails - http://edgeguides.rubyonrails.org/action_controller_overview.html#strong-parameters

### Jquery problems

Just because Cocoon gem is adding / removing fields, does not mean that the Jquery is working.  With Jquery, there's 5 or 6 places it can go wrong OR everything can be "right", but duplicate code base can cause conflicts.  

_How to recognize_

* You can see buttons/tabs/links, but click something & nothing happens
* Not everything you programmed is happening
* Other Jquery stuff (bootstrap, widgets, etc) stop working
* You might or might not see your assets in the chrome web console in the `elements` section
* If you try logging something to the web browser console, it doesn't show up

_Classes of Jquery issues_

* Rails asset pipe line - assets not loading (in webconsole)
  *  lack of `javascript_include_tag`
  *  `javascript_include_tag` not side the header or header tag not closed
  *  lack of `//= .` at the end of the `application.js`
  *  your files are not in the `app/assets/javascript` directory to be included
  *  new changes aren't being reflected in the chrome web browser `elements` or the codebase via web
  *  automatically generated `.coffee` files in the assets directory, conflicting with `.js` files if you don't use coffeescript

* Non-responsive / Conflicts
  * Duplicates of the Jquery source files
    * Slow loads
    * Sudden flashes or effects
    * Most of the time there is no sign, your cocoon fields will appear, but none of the effects will work






