# JSCL HOW-TO

This page is not intent to be a comprehensive JSCL user documentation, nor a page of FAQ (since those Lisp wizards never ask, they just dig into the code and cast the spell).

This is a page for those non-wizard JSCL users to find some clues to do something, with extra links for them to find out more.

Please feel free to edit this page, add more examples or more questions.

# Table of Contents

* [How to alert](how-to-alert)
* [How to access JS object in JSCL](how-to-access-js-object-in-jscl)
* [How to access JSCL function in JS](how-to-access-jscl-function-in-js)
* [How to add JSCL function to DOM event listener as callback](how-to-add-jscl-function-to-dom-event-listener-as-callback)
* [How to compile my Lisp file](how-to-compile-my-lisp-file)
* [How to compile my Lisp file and expose functions/macros to the REPL](how-to-compile-my-lisp-file-and-expose-functionsmacros-to-the-repl)

## How to alert?

```lisp
(#j:alert "this is an alert")
```

<img width="662" alt="imagen" src="https://user-images.githubusercontent.com/1756956/233224267-445e426c-c447-4ed0-b0b5-8e5be3f61904.png">

## How to access JS object in JSCL?

With `#j:` and replace dot `.` with `:`, you can access almost everything.

To find out more:

https://github.com/jscl-project/jscl/wiki/JSCL-and-manipulations-with-JS-objects

https://github.com/jscl-project/jscl/wiki/FFI-Design-Discussions

```lisp
#j:navigator:appVersion
```

<img width="1079" alt="imagen" src="https://user-images.githubusercontent.com/1756956/233224966-26c2cd26-b75d-4536-a841-b715883e9abf.png">

## how to access JSCL function in JS?

This might not be the best way, but this is the only method I know.

```lisp
(defun hello () (#j:console:log "Hello, World!"))
(setf #j:hello #'hello)
```

![imagen](https://user-images.githubusercontent.com/1756956/233225405-5c28f14d-2267-4837-9608-84158582585d.png)

## How to add JSCL function to DOM event listener as callback?

I don't know, please edit this.

## How to compile my Lisp file?

TODO

## How to compile my Lisp file and expose functions/macros to the REPL?

TODO