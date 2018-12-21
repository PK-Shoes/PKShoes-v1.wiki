##### Table of Contents  
[1  Overview](#overview)<br/>
[2  Setup](#setup)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[2.1  Mac](#mac)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[2.2  Windows](#windows)<br/>
[3  Style Guide](#styleguide)<br/>
[4  Ruby On Rails](#rubyonrails)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[4.1  Quality Enforcement](#qualityenforcement)<br/>

<a name="overview"/>

# Overview

Best project practices here. We'll be using Ruby on Rails with PostgreSQL.

<a name="setup"/>

# Setup

To install Rails, see the following:

- https://gorails.com/setup

<a name="mac"/>

## Mac

It is recommended to setup Ruby on Mac via [rbenv](https://github.com/rbenv/rbenv). Installation guide below:

- https://github.com/rbenv/rbenv#homebrew-on-macos

<a name="windows"/>

## Windows

The guide for [gorails for windows 10](https://gorails.com/setup/windows/10) is still a WIP since Bash on Ubuntu for Windows Linux Subsystem is still in beta. Just in case you have no luck with that, you may use the two guides below:

- https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres
- https://medium.com/@colinrubbert/installing-ruby-on-rails-in-windows-10-w-bash-postgresql-e48e55954fbf

<a name="styleguide"/>

# Style Guide

[Rubocop](https://github.com/bbatsov/rubocop) gem enforces the style you will  use. 

The creator of Rubocop have a sample guide for style practices here:

- https://github.com/bbatsov/ruby-style-guide

<a name="rubyonrails"/>

# Ruby On Rails

<a name="qualityenforcement"/>

## Quality Enforcement

The following gems shall be used or should be used to automatically check code quality to ensure that it follows the best practices:

- [Rubocop](https://github.com/bbatsov/rubocop) : Style Analysis
- [Brakeman](https://github.com/presidentbeef/brakeman) : Security Analysis
- [Bullet](https://github.com/flyerhzm/bullet) : Query Performance