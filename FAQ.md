#labels Featured


# Frequently Asked Questions

## How to get help?

After you have carefully read the appropriate wiki pages: [FAQ](FAQ.md), HowTo, [Installation](Installation.md), and [Introduction](Introduction.md) you can ask questions at the [Biopieces Google Group](https://groups.google.com/forum/?fromgroups=#!forum/biopieces).

Remember to state a reason for signing up to the group, since Google Groups are plagued by spam-bots.

## Bugs & Issues

Please report bugs and issues in the issue tracker [here](http://code.google.com/p/biopieces/issues/list).

## Problems with Ruby

### RubyInline

Several people have reported problems with Ruby's requirement on RubyInline.

Biopieces uses an external gem (or module) called RubyInline to allow embedded
C code that speed certain things up dramatically, so RubyInline is great.

RubyInline should not be confused with the `inline` gem which is an entirely different gem that for
stupid reasons have been allowed on RubyForge even if RubyInline has been invoked by `require inline`
years before the confusing `inline` gem.

If running `bp_test` suggests that RubyInline is not installed, you should install it using the command:

```
sudo gem install RubyInline
```

Now, if you get the following error:

```
sudo gem install RubyInline
ERROR:  Error installing RubyInline:
    ZenTest requires RubyGems version ~> 1.8. Try 'gem update --system' to update 
```

This indicates that your version of gem is too old. This has been observed on Debian, and Ubuntu.

One solution is to download, compile, and install your own version of Ruby along with the required gems gnuplot, narray, and RubyInline.

Remove everything Ruby from the system first and then download, compile and install Ruby from scratch. First prerequisites:

```
sudo apt-get install build-essential libyaml-dev
```

And then:

```
cd /usr/local/src
sudo wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p125.tar.gz
sudo tar -zxvf ruby-1.9.3-p125.tar.gz
cd ruby-1.9.3-p125
sudo ./configure
sudo ./make
sudo ./make install
sudo gem update --system
sudo gem install gnuplot
sudo gem install narray
sudo gem install RubyInline
```

This is what the [ruby\_installer.sh](http://code.google.com/p/biopieces/downloads/detail?name=ruby_installer.sh) script in the download section does.


## Errors and Warnings during installation or bp\_test

If you run the Biopieces installer or bp\_test and encounter WARNINGS or ERRORS in the summary line like this:

```
Biopieces tested: 72  Tests run: 219  OK: 207  FAIL: 10  WARNING: 2  Time: 46 secs
```

This is most likely caused by missing auxiliary programs. Biopieces uses third-party programs required for specific Biopieces to work. When these programs are not
found WARNINGS are issued and when testing the affectected Biopieces ERRORS will be raised. However, the remaining Biopieces should work just fine. There is a list
of required auxiliary programs [here](http://code.google.com/p/biopieces/wiki/Installation#External_Tools).

Now, to get rid of the warnings (and some of the errors) you need to find out what third-party
software is missing. Locate the Biopieces that when tested results in ERROR and run that Biopiece with the `-?` switch. The **Description** section should tell what
third-party programs are needed. So, to get e.g. [create\_blast\_index](create_blast_index.md) and [blast\_seq](blast_seq.md) to work you need to install BLAST. [patscan\_seq](patscan_seq.md), [pcr\_seq](pcr_seq.md), and [find\_adaptor](find_adaptor.md)
requires scan\_for\_matches which is found [here](http://blog.theseed.org/servers/2010/07/scan-for-matches.html).