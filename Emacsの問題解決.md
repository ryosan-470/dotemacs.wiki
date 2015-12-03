# Key sequence __ starts with non-prefix key _ って出た時の対処法は?
例えば<kbd>C-m</kbd>を使いたいのに使えないときにこのようなエラーが出る.こんな時は古い設定を消してしまえば上書きしてしまうことができる.

```elisp
(global-set-key (kbd "C-m") nil)
```

http://emacslife.com/read-lisp-tweak-emacs/beginner-3-make-things-more-convenient.html