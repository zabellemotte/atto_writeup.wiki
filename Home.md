To enable a customized version of Atto in the assignment, you perhaps need to tweak your Moodle configuration as follows (this should be done in moodle core in future):
> --- a/lib/form/editor.php
> +++ b/lib/form/editor.php
> @@ -99,6 +99,11 @@ class MoodleQuickForm_editor extends HTML_QuickForm_element implements templatab
>          // Note: for some reason the code using this setting does not like bools.
>          $this->_options['subdirs'] = (int)($this->_options['subdirs'] == 1);
>  
> +        // Atto toolbar options.
> +        if (!empty($options['atto:toolbar'])) {
> +            $this->_options['atto:toolbar'] = $options['atto:toolbar'];
> +        }
> +
>          editors_head_setup();


Source : https://moodle.org/mod/forum/discuss.php?d=380163


