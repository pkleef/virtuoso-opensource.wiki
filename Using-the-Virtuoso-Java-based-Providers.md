# Virtuoso JDBC based Providers
<small>Copyright &copy; 2025 OpenLink Software <support@openlinksw.com></small>

# Maven Central
All Virtuoso based Java based providers can be downloaded directly from [Maven Central](https://central.sonatype.com/search?q=com.openlinksw)

You can use the snippets on the respective overview pages as an example on how to hook this provider directly into your own project's build environment.

## RDF4j Providers
This provider implements the [RDF4j API](https://rdf4j.org/).

### Virtuoso RDFj4 4.x Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virt_rdf4j_v4_0)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virt_rdf4j_v4_0)

Please see the [virt_rdf4j provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virt_rdf4j_v4_0/overview) for more information.


## Jena Providers
These providers implement the [Apache Jena RDF API](https://jena.apache.org/index.html)

### Virtuoso Jena 4.x Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virt_jena4_4)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virt_jena4_4)

Please see the [virt_jena4 provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virt_jena4_4/overview) for more information.

### Virtuoso Jena 3.x Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virt_jena3_10)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virt_jena3_10)

Please see the [virt_jena3 provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virt_jena3_10/overview) for more information.

## JDBC Providers
These providers implement the [Java JDBC API](https://www.oracle.com/java/technologies/javase/javase-tech-database.html)

### Virtuoso JDBC 4.3 Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virtjdbc4_3)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virtjdbc4_3)

Please see the [virtjdbc4_3 provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virtjdbc4_3/overview) for more information.

### Virtuoso JDBC 4.2 Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virtjdbc4_2)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virtjdbc4_2)

Please see the [virtjdbc4_2 provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virtjdbc4_2/overview) for more information.

### Virtuoso JDBC 4.1 Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virtjdbc4_1)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virtjdbc4_1)

Please see the [virtjdbc4_1 provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virtjdbc4_1/overview) for more information.

### Virtuoso JDBC 4 Provider
![Version](https://img.shields.io/maven-central/v/com.openlinksw/virtjdbc4)
![Updated](https://img.shields.io/maven-central/last-update/com.openlinksw/virtjdbc4)

Please see the [virtjdbc4 provider Overview page on Maven Central](https://central.sonatype.com/artifact/com.openlinksw/virtjdbc4/overview) for more information.

# Binary artifacts in the source tree
For now OpenLink still commits the latest binary versions of these .JAR files in the source tree. These providers are installed into the `$(prefix)/lib` directory.

**NOTE:** As most Java based build methods can use Maven Central dependencies we advice you to pull these providers directly from there.
