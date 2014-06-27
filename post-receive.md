    #!/bin/bash
    # your-site.git/hooks/post-receive

    TMP_GIT_CLONE=$HOME/tmp/repo
    TMP_WWW=$HOME/tmp/site
    PUBLIC_WWW=$HOME/public_html

    git clone $GIT_REPO $TMP_GIT_CLONE
    jekyll build -s $TMP_GIT_CLONE -d $TMP_WWW
    rm -Rf $TMP_GIT_CLONE
    cp -r $TMP_WWW/* $PUBLIC_WWW
    rm -Rf $TMP_WWW
    exit 0