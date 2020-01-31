# Intro
ARC composed of grid-manager (A-REX, ARC-CE or ARC Resource-coupled EXecution service). 
Information: ARIS + EGIIS, ARC and Glue (glite) schemas. Both ARC and gLite use BDII on top of the LDAP server.
Accounting: ARC usage can be submitted to SGAS and then converted to APEL, or directly to APEL.
ARC6 is getting rid of gridftpd (to xrootd or httpd) and 

Being part of EGI requires registration in the Grid Configuration Database (GOCDB) first.

# GOCDB config for ARC
* Site GIIS URL, the ldap endpoint for GLUE2 info: `ldap://ce01.grid.nchc.org.tw:2135/GLUE2DomainID=urn:ad:TW-NCHC,o=glue`
* * Old one is `ldap://ce02.grid.nchc.org.tw:2170/mds-vo-name=TW-NCHC,o=grid`
* Service `ARC-CE` endpoint to specify the GLUE2 LDAP: `ldap://ce01.grid.nchc.org.tw:2135/GLUE2GroupID=services,o=glue`

# Check config:
* See [Regi on EGI](https://wiki.nordugrid.org/wiki/Service_Registration)
* Check site/AdminDomain: `ldapsearch -x -LLL -h ce01.grid.nchc.org.tw -p 2135 -b 'GLUE2DomainID=urn:ad:TW-NCHC,o=glue'`
* Check service: `ldapsearch -x -LLL -h ce01.grid.nchc.org.tw -p 2135 -b 'GLUE2GroupID=services,o=glue'`
* Check the domain and service in TopBDII: 

        ldapsearch -x -LLL -h lcg-bdii.cern.ch -p 2170 -b 'GLUE2DomainID=urn:ad:TW-NCHC,GLUE2GroupID=grid,o=glue' -s base
        ldapsearch -x -LLL -h lcg-bdii.cern.ch -p 2170 -b 'GLUE2GroupiID=services,GLUE2DomainID=urn:ad:TW-NCHC,GLUE2GroupID=grid,o=glue'


# Ref:
* [EGI publish](https://wiki.egi.eu/wiki/MAN01_How_to_publish_Site_Information)
* See [List of GOCDB service](https://wiki.egi.eu/wiki/GOCDB/Input_System_User_Documentation)
* [Old paper about BDII](http://cds.cern.ch/record/865688/files/p723.pdf)


# ARC6 on C7
* Install emi-site-bdii
* Install ldap...