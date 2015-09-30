Android stores its CA certificates in /etc/security/cacerts/, so you can put YOUR CA certificate there. But what many chinese blogs fail to tell you is that you should rename your certificate file according to its subject hash. Many many thanks to [this page](http://forum.cyanogenmod.org/topic/82875-installing-cacert-certificates-on-android-as-system-credentials-without-lockscreen/).

* Java

Check out the codes in com.handhandlab.agentdroid/cert/CertHelper.X509_NAME_hash();

REF:[http://stackoverflow.com/questions/19237167/the-new-subject-hash-openssl-algorithm-differs](http://stackoverflow.com/questions/19237167/the-new-subject-hash-openssl-algorithm-differs)

* Openssl C Api

Very simple:

X509_subject_hash_old();