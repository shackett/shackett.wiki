## Example .bashrc

```bash
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# User specific aliases and functions

PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
PATH=/opt/Python/3.7.7/bin:$PATH/usr/lib:$HOME/.local/bin:$HOME/bin$PATH

# The next line updates PATH for the Google Cloud SDK.
if [ -f '/home/sean/google-cloud-sdk/path.bash.inc' ]; then . '/home/sean/google-cloud-sdk/path.bash.inc'; fi

# The next line enables shell command completion for gcloud.
if [ -f '/home/sean/google-cloud-sdk/completion.bash.inc' ]; then . '/home/sean/google-cloud-sdk/completion.bash.inc'; fi

# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/home/sean/anaconda3/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/home/sean/anaconda3/etc/profile.d/conda.sh" ]; then
        . "/home/sean/anaconda3/etc/profile.d/conda.sh"
    else
        export PATH="/home/sean/anaconda3/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<

export PATH

alias R=/usr/bin/R
alias Rscript=/usr/bin/R

umask 0002
```

## Example .bash_profile

```bash
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi
```