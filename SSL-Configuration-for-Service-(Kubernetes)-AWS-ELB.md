### SSL Configuration for AWS ELB (Kubernetes Service)
0. Get cloudflate tool - `cfssl` and make sure you have `aws-cli` installed and configured
1. Create CA
  ```
cat <<EOF >csr_ca.json
{
  "CN": "My Awesome CA",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
    "names": [
       {
         "C": "US",
         "L": "San Francisco",
         "O": "My Awesome Company",
         "OU": "CA Secsr_ca.jsonrvices",
         "ST": "California"
       }
    ]
}
EOF
 ```
3. Upload Certificates
  ```
aws iam upload-server-certificate --server-certificate-name cf \
  --certificate-body file://ca.pem --private-key file://ca-key.pem
  ```
4. List Certificates
```
$ aws iam list-server-certificates
SERVERCERTIFICATEMETADATALIST	arn:aws:iam::xxxxx:server-certificate/cf	2023-04-30T07:52:00Z	/	ASCAIxxxxxCHES3FxxIQO	cf	2018-05-01T08:17:30Z
```
6. Specify Annotation in Kuberenetes service
  `"service.beta.kubernetes.io/aws-load-balancer-ssl-cert": "arn:aws:iam::xxxxx:server-certificate/cf"`