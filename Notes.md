Quick Notes:

Các bước cần làm cho 1 event mới:
 * update cái site
 * update cái hình socialImage đúng thông tin
 * tạo ticket box
 * tạo event FB rồi mới share link

To install jekyll 3 to work with gh-pages

    $ sudo apt-get install rbenv
    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
    $ rbenv install -v 2.2.3 
    $ rbenv global 2.2.3
    $ gem install bundle
    $ gem install jekyll
    $ cd tradahacking
    $ bundle install
    
To run local test site

    $ jekyll serve -H 192.168.122.133

To create archive for each Trada event:

    # edit _config.yml, set
    #    archive: true
    # add event to _data/archives.yml   
    $ jekyll build -b /archives/01
    $ cp -rp _site/ archives/01

To update facebook image, copy new image to img/seo/, edit _config.yml file and update socialImageSrcFacebook file name

    socialImageSrcFacebook: "/img/seo/sharing-facebook0.png"

Ask facebook to re-scrape URL <https://developers.facebook.com/tools/debug/sharing/?q=trada.vnsecurity.net>
