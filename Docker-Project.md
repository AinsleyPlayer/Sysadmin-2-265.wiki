Using Nginx to create a web server

Start off by running the command ‘sudo mkdir -p /var/www/html && cd /var/www/html’ and then ‘sudp vim index.html’ and insert in the following code as shown after I ran the command ‘cat index.html’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/25f972b2-3e0f-4417-844d-5d034e8b9c7b)


Now that we have created the page that will exist, we are going to make our docker-compose.yaml file for Nginx

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b2f667e2-1ca9-42d4-b374-2824d8028b3c)

And fill the file with the following while in insert mode


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/92785c10-c296-4356-b381-c92c6d48993e)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/fd047227-af19-4f0a-87de-37fa7e621b49)

And then run the command ‘docker-compose up -d’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/3e9f20b4-ef45-4a89-af07-b518223414b7)

And to make sure it is running, run the command ‘docker-compose ps’


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/d71537c0-b481-42e3-8f32-8eab32a8c548)

And open a browser and type in ‘http://docker02-ainsley:9999/’ and see the page!!!!

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/7cc952f9-f78f-49fd-a324-c149aad79619)



Docker compose file: https://github.com/AinsleyPlayer/Sysadmin-2-265/commit/f41198acb9ca74916fd42c95afbeb259b1beaa82

Test Video: https://champlain.instructuremedia.com/embed/959f65aa-1d0c-4131-9c73-ed86c34b0d15










https://www.docker.com/blog/how-to-use-the-official-nginx-docker-image/
https://zomro.com/blog/faq/317-kak-ustanovit-nginx-v-docker-compose

