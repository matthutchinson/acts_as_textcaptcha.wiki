Due to a relatively [security hole](https://github.com/matthutchinson/acts_as_textcaptcha/issues/15) that could allow bots to by-pass textcaptcha's, it was necessary to re-engineer the gem for the v4.0.0 release.

Thanks to [Jeffrey Lim](https://github.com/jf) for spotting this and raising the issue. 

Upgrading is straightforward;

* Rename `spam_question` to `textcaptcha_question`
* Rename `spam_answer` to `textcaptcha_answer`
* Any [strong parameter](http://weblog.rubyonrails.org/2012/3/21/strong-parameters/) calls should include the `textcaptcha_answer` and `textcaptcha_key` fields;

    params.require(:comment).permit(:textcaptcha_answer, :textcaptcha_key, ... )

