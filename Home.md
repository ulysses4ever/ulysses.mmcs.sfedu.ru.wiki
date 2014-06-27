The sources presented in this repo is for my personal home page on a faculty server.

My site is built with Jekyll engine which provides an ability to use Markdown (or Textile) light-weighted markup instead of plain HTML. Jekyll is a Ruby application (gem) see [\[1\]](http://jekyllrb.com/).

The deployment process for my site is handled as described here [\[2\]](http://jekyllrb.com/docs/deployment-methods/#git-post-receive-hook) under the header “Git post-receive hook”. In particular, remote repository for my site is also located on a faculty's server and every time something is being pushed into it the post-receive hook is triggered. THe hook is a tiny shell script which creates temporary working copy on the server, runs Jekyll and puts produced results in a ~/public_html directory.

***

В этом репозитории содержатся исходные коды моей домашней странички на сервере Мехмата ЮФУ.

Сайт сделан на движке Джекилл, который позволяет избавиться от тяжеловесного HTML в пользу легковесного Markdown (или Textile). Джекилл это приложение (гема) на Руби [1].

Процесс развёртывания сайта сделан по инструкции [2], заголовок “Git post-receive hook”. В частности, удалённый репозиторий моего сайта находится не только здесь, на ГитХабе, но и на факультетском сервере, и каждый раз когда в него что-то пушится, срабатывает специальный хук. Хук представляет сбой маленький сценарий командного интерпретатора Bash, который создаёт временную рабочую копию на том же сервере, запускает Джекилл и результаты складывает в ~/public_html.