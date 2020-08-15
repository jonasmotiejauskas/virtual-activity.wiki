This page explains how to set up local sertificates on aspnetcore based projects

## Generating certificate file
1. Create a new directory on the side (not in src project 
1. Run the command in a linux based shell (or other shell that supports openssl):
> `openssl req -x509 -out localhost.crt -keyout localhost.key \
  -newkey rsa:2048 -nodes -sha256 \
  -subj '/CN=localhost' -extensions EXT -config <( \
   printf "[dn]\nCN=localhost\n[req]\ndistinguished_name = dn\n[EXT]\nsubjectAltName=DNS:localhost\nkeyUsage=digitalSignature\nextendedKeyUsage=serverAuth")`