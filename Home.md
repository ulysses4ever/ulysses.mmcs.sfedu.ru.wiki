В этом репозитории содержатся исходные коды моей [домашней странички][HP] на сервере Мехмата ЮФУ.

Сайт сделан на движке Джекилл, который позволяет избавиться от тяжеловесного HTML в пользу легковесного Markdown (или Textile). Джекилл это приложение (гема) на Руби [\[1\]][Jekyll], по данному набору шаблонов HTML/CSS/Markdown/etc.-файлов оно генерирует статический сайт (HTML/CSS). То есть никаких ПоХаПе и Мускулей.

Процесс развёртывания сайта сделан по инструкции [\[2\]][Deploy], раздел “Git post-receive hook”. В частности, удалённый репозиторий моего сайта находится не только здесь, на ГитХабе, но и на факультетском сервере, и каждый раз когда в него что-то пушится, срабатывает специальный хук. Хук представляет сбой маленький сценарий командного интерпретатора Bash ([см. код][hook]), который создаёт временную рабочую копию на том же сервере, запускает Джекилл и результаты складывает в ~/public_html.

В качестве шаблона для сайта был использован poole [\[3\]][poole], который смотрится достаточно просто, как это принято в оформлении домашних страниц академических сотрудников. Информация со старых HTML-страниц была сконвертирована в Маркдаун с помощью [\[4\]][tomd].

***

The sources presented in this repo is for my [personal home page][HP] on a faculty server.

My site is built with Jekyll engine which provides an ability to use Markdown (or Textile) light-weighted markup instead of plain HTML. Jekyll is a Ruby application (gem), cf. [\[1\]][Jekyll]. Given a set of templated HTML/CSS/Markdown/etc. it generates static web site (HTML/CSS). No PHP/*SQL involved.

The deployment process for my site is handled as described here [\[2\]][Deploy] under the header “Git post-receive hook”. In particular, remote repository for my site is also located on a faculty's server and every time something is being pushed into it the post-receive hook is triggered. THe hook is a tiny shell script ([cf. source][hook]) which creates temporary working copy on the server, runs Jekyll and puts produced results in a ~/public_html directory.

The poole [\[3\]][poole] template was used to form a “light” layout of the site as it adopted between academicians. Old HTML pages from the previous version of my site were converter to MD with [\[4\]][tomd].

[Jekyll]: http://jekyllrb.com/
[Deploy]: http://jekyllrb.com/docs/deployment-methods/#git-post-receive-hook
[poole]: https://github.com/poole/poole
[hook]: https://github.com/ulysses4ever/ulysses.mmcs.sfedu.ru/wiki/post-receive
[HP]: http://mmcs.sfedu.ru/~ulysses/
[tomd]: http://domchristie.github.io/to-markdown/