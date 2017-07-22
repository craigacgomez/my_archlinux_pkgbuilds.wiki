```shell-script
#
# ~/.bashrc
#

# If not running interactively, don't do anything
[[ $- != *i* ]] && return

# Change the window title of X terminals
case ${TERM} in
    xterm*|rxvt*|Eterm*|aterm|kterm|gnome*|interix|konsole*)
        PROMPT_COMMAND='echo -ne "\033]0;${USER}@${HOSTNAME%%.*}:${PWD/#$HOME/~}\007"'
        ;;
    screen*)
        PROMPT_COMMAND='echo -ne "\033_${USER}@${HOSTNAME%%.*}:${PWD/#$HOME/~}\033\\"'
        ;;
esac

# Shell options
shopt -s cdspell
shopt -s cdable_vars
shopt -s no_empty_cmd_completion
shopt -s checkhash
shopt -s checkwinsize
shopt -s cmdhist
shopt -s expand_aliases
shopt -s histappend

use_color=true

# Set colorful PS1 only on colorful terminals.
# dircolors --print-database uses its own built-in database
# instead of using /etc/DIR_COLORS.  Try to use the external file
# first to take advantage of user additions.  Use internal bash
# globbing instead of external grep binary.
safe_term=${TERM//[^[:alnum:]]/?}   # sanitize TERM
match_lhs=""
[[ -f ~/.dir_colors   ]] && match_lhs="${match_lhs}$(<~/.dir_colors)"
[[ -f /etc/DIR_COLORS ]] && match_lhs="${match_lhs}$(</etc/DIR_COLORS)"
[[ -z ${match_lhs}    ]] \
    && type -P dircolors >/dev/null \
    && match_lhs=$(dircolors --print-database)
[[ $'\n'${match_lhs} == *$'\n'"TERM "${safe_term}* ]] && use_color=true

if ${use_color} ; then
    # Enable colors for ls, etc.  Prefer ~/.dir_colors #64489
    if type -P dircolors >/dev/null ; then
        if [[ -f ~/.dir_colors ]] ; then
            eval $(dircolors -b ~/.dir_colors)
        elif [[ -f /etc/DIR_COLORS ]] ; then
            eval $(dircolors -b /etc/DIR_COLORS)
        fi
    fi

    if [[ ${EUID} == 0 ]] ; then
        PS1='\[\033[01;31m\][\h\[\033[01;36m\] \W\[\033[01;31m\]]\$\[\033[00m\] '
    else
        PS1='\[\033[01;32m\][\u@\h\[\033[01;37m\] \W\[\033[01;32m\]]\$\[\033[00m\] '
    fi

    alias ls='ls --color=auto'
    alias grep='grep --colour=auto'
    alias egrep='egrep --colour=auto'
    alias fgrep='fgrep --colour=auto'
else
    if [[ ${EUID} == 0 ]] ; then
        # show root@ when we don't have colors
        PS1='\u@\h \W \$ '
    else
        PS1='\u@\h \w \$ '
    fi
fi

unset use_color safe_term match_lhs sh

# Prevent accidentally clobbering files.
alias rm='rm -iv'
alias cp='cp -iv'
alias mv='mv -iv'

alias mkdir='mkdir -p'
alias df='df -h'                          # human-readable sizes
alias free='free -m'                      # show sizes in MB
alias grep='grep --color=auto'

# The 'ls' family
alias ls='ls -h --color'                        # Add colors for filetype and  human-readable sizes by default on 'ls'
alias lx='ls -lXB'                              # Sort by extension.
alias lk='ls -lSr'                              # Sort by size, biggest last.
alias lt='ls -ltr'                              # Sort by date, most recent last.
alias lc='ls -ltcr'                             # Sort by/show change time,most recent last.
alias lu='ls -ltur'                             # Sort by/show access time,most recent last.
alias ll="ls -lv --group-directories-first"     # The ubiquitous 'll': directories first, with alphanumeric sorting
alias lm='ll | more'                            # Pipe through 'more'
alias lr='ll -R'                                # Recursive ls.
alias la='ll -A'                                # Show hidden files.
alias tree='tree -Csuh'                         # Nice alternative to 'recursive ls' ...

alias diff='colordiff'

xhost +local:root > /dev/null 2>&1

# Better yaourt colors
export YAOURT_COLORS="nb=1:pkg=1:ver=1;32:lver=1;45:installed=1;42:grp=1;34:od=1;41;5:votes=1;44:dsc=0:other=1;35"

# Shorter history
export HISTCONTROL=ignoredups

# Bash completion
[ -r /usr/share/bash-completion/bash_completion  ] && . /usr/share/bash-completion/bash_completion

[ -r /usr/share/doc/pkgfile/command-not-found.bash  ] && . /usr/share/doc/pkgfile/command-not-found.bash

if [ $TILIX_ID ] || [ $VTE_VERSION ]; then
    source /etc/profile.d/vte.sh
fi

```