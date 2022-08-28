`sudo apt-get install build-essential fakeroot dpkg-dev -y`  
`sudo apt-get build-dep git -y`  
`sudo cp /etc/apt/sources.list /etc/apt/sources.list~`  
`sudo sed -Ei 's/^# deb-src /deb-src /' /etc/apt/sources.list`  
`sudo apt-get update`  
`sudo apt-get build-dep git -y`  
`sudo apt-get install libcurl4-openssl-dev -y`  
`cd ~`  
`mkdir source-git`  
`cd source-git/`  
`apt-get source git`  
`cd git-2.*.*/`  
`sed -i -- 's/libcurl4-gnutls-dev/libcurl4-openssl-dev/' ./debian/control`  
`sed -i -- '/TEST\s*=\s*test/d' ./debian/rules`  
`dpkg-buildpackage -rfakeroot -b -uc -us`  
`sudo dpkg -i ../git_*ubuntu*.deb
`

Command lines from:
* [GnuTLS recv error (-110): The TLS connection was non-properly terminated - Stack Overflow](https://stackoverflow.com/questions/52529639/gnutls-recv-error-110-the-tls-connection-was-non-properly-terminated/52530617#52530617)  
* [Error :: You must put some 'source' URIs in your sources.list - Ask Ubuntu](https://askubuntu.com/questions/496549/error-you-must-put-some-source-uris-in-your-sources-list)