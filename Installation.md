# Installing [youtube-dl](http://rg3.github.io/youtube-dl/) (not the gem)
For youtube-dl.rb (the gem) to work, it needs youtube-dl (the tool) to be installed. By default the gem ships with a Python script and a Windows exe version of youtube-dl. The Windows exe includes the Python runtime, whereas the python script does not. It requires the [Python](https://www.python.org/) interpreter, version 2.6, 2.7, or 3.2+, and it is not platform specific. 

## The hard way

Using `curl`

```bash
sudo curl https://yt-dl.org/latest/youtube-dl -o /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```

or with a recent `wget`

```bash
sudo wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```

Windows users can [download a .exe file](https://yt-dl.org/latest/youtube-dl.exe) and place it in their home directory or any other location on their [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

## The slightly easier way

OS X users can install youtube-dl with [Homebrew](http://brew.sh/).

```bash
brew install youtube-dl
```

If you have [pip](https://pip.pypa.io/en/stable/) installed, you can do

```bash 
[sudo] pip install youtube-dl
```

## The METAL way

```bash
git clone https://github.com/rg3/youtube-dl.git
...
```

# Installing youtube-dl.rb (the gem)

Add this line to your application's Gemfile:

```ruby
gem 'youtube-dl.rb'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install youtube-dl.rb

Installing from source:

    $ git clone https://github.com/layer8x/youtube-dl.rb.git
    $ cd youtube-dl.rb
    $ bundle install
    $ rake install