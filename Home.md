Saferm -- wrapper for rm command  to prevent accidental deletion of important files

Copyright (C) 2019 Nikolai Bezroukov

Perl wrapper for rm which prevents accidental deletions using a set of regular expressions. 

## Introduction

The key idea is to use a set of Perl regular expression to detect "creative uses of rm" -- situation when system files or important user files are accidentlaly deleted.
 
Default set of protection regex (perl regular expressions) is provided within  the  utility and is wrtten to /etc/saferm.conf on the first invocation, if no such file exists.

Default /etc/saferm.conf is written for RHEL 6/7 and /etc/saferm.conf needs to be manually adapted to other flavors of Linux

The unitlity performs additional "sanity" checks if -r (or -R) option is specified

Normally should be aliased to rm command, so that it is used only for interactive sessions.

# OPTIONS:
`--help -- prints the help screen and exits`
`-<number> -- allow to specify the upper limit for deleted files (the default is 100).`
For example
`saferm -1000 /Data/Old_backup/*htm`

All other options are passed to rm command unchanged.

# Configuration

The utility uses two configuration files:

1. /etc/saferm.conf  System configuration filer (usually contains protection of system directories). If absent the utility writes it on the first invocation, it is run as root. 

1.     ~/.saferm.conf    Private configuration file (usually contains regex to protect vital user directories). duplicate entries in this file overwrite entries in system contifuration file 

# Operation

The utility reads the set of "typed" regular expression  and then creates the list of files to be deleted. Each regular exprssion  is applied only to the files of specified type. 

Four types are currently accepted: 
1. l- link
1. f - file
1. d - directory
1. a - any type

Each file is analyzed against the set of regular expressions compatible with the type of this file.

If no rules are violated the utility generate and executes rm command with three additional options --one-filesystem, -I and -v

If recursive key is given only one argument is accepted for safety reasons. Also rm command is generated, but not executed.

## Installation

Currently installation consists of copying the  script into one of the directories on your path an creation of the alias to this place. For example

alias rm='/usr/bin/saferm'

The program uses two blacklists (system-wide and user-specific), each of which consists of set of "typed" (see acceptable types below) Perl regular expressions.

Defaults are /etc/saferm.conf and ~/.saferm.conf . They can be overwritten via env. variables saferm_conf and saferm_private_conf, correspondingly. 

## Dependencies

This utility depends on Perl and tree. Please note that in RHEL 7 minimal install the utility tree is not included and needs to be installed separatly via
`yum install tree` 

## System configuration file

The first is so called system-wide blacklist which is located in /etc/saferm.conf. If it does not exist on the first invocation it will be created from the default blacklist in the script. 
`#`
`# ====================== TYPES OF CHECKS ================================`
`# === IMPLEMENTED ===`
`# a -- absolute protection using supplied prefix; type of object does not matter (for example, it can be iether link or directory)`
`# d -- Protected only if match is a directory.`
`# l -- protected only if the match is a link`
`# f -- protected only if the match is a file`

`# 1: All level 2 directories`
`^/\w+$ d`
`# 2: All files in /boot are protected`
`^/boot($|/) a`
`# 3: All files in /dev are protected`
`^/dev($|/) a`
`# 4: /root/bin and root/.ssh directorories`
`^/root($|/bin$|.ssh$)' d`
`# 5: dot files in root`
`^/root/\.bash f`
`# 6: Files directly in /etc, not in subdirectories`
`^/etc/([-\w]+($|\.conf)) f`
`# 7: Subdirectories of /etc including .d .daily directories such as profile.d yum.d`
`^/etc/[-\w]+($|.\w+$)' d`
`# 8: Home directories (diectories only, not the content; they should be removed with userdel not rm`
`^/home/\w+/$ d`
`# 9: Dot files and files in .ssh directory`
`^/home/\w+/(\.ssh|\.bash) f`
`# 10: Proc directory`
`^/proc($|/) a`
`# 11: Links introduced in RHEL7`
`^/bin$|^/sbin$|^/lib$|^lib64$ l`
`# 12: /sys`
`^/sys$' a`
`# 13: Subdirectories in /usr are protected`
`^/usr($|\w+) d`
`# 14: subdirectories of /var`
`^/var($|\w+) d`
`# 15: log file`
`^/var/log/messages f`
`#`
`# Site customarization`
`#`
`# 16: subdirectories in Apps`
`^/Apps($|\w+/$) d`
`# 17: Subdiretories in Scratch`
`^/Scratch($|/\w+/$)' d`
`# 18: .ssh directories on any level of nesting`
`^.*/\.ssh$ d`

After that you can edit it to adapt to your system (default system blacklist is Red Hat oriented)

## User (or private)  configuration file

The second is user blacklist lives in ~/.saferm  and can add to system blacklist directories and files that are important for you. 

In the future this script might also allow to use a certain combination of owner and group (for example root:sys) as a poor man system attribute (Unix does not have system attribute for files and directories). We need to see if this feature is useful.  

See also 

[Creative uses of rm](http://www.softpanorama.org/Admin/Horror_stories/creative_uses_of_rm.shtml)

[safe-rm](https://launchpad.net/safe-rm) another, more simple wrapper also written in Perl, that uses text strings instead of regular expressions. 