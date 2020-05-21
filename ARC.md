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

* Check the glue service: 

        ldapsearch -x -h ce01.grid.nchc.org.tw -p 2170 -b mds-vo-name=TW-NCHC,o=grid objectclass=GlueService | perl -p00e 's/\r?\n //g' | grep Endpoint:
        
        GlueServiceEndpoint: gsiftp://ce02.grid.nchc.org.tw:2811/jobs
        GlueServiceEndpoint: httpg://se01.grid.nchc.org.tw:8446/srm/managerv2

* Check glue2:

        ldapsearch -x -h ce02.grid.nchc.org.tw -p 2170 -b GLUE2DomainID=TW-NCHC,o=glue objectclass=GLUE2Endpoint | perl -p00e 's/\r?\n //g' | grep URL:
        GLUE2EndpointURL: https://se01.grid.nchc.org.tw:443
        GLUE2EndpointURL: xroot://se01.grid.nchc.org.tw:1094
        GLUE2EndpointURL: https://se01.grid.nchc.org.tw:443
        GLUE2EndpointURL: gsiftp://se01.grid.nchc.org.tw:2811
        GLUE2EndpointURL: httpg://se01.grid.nchc.org.tw:8446/srm/managerv2
        GLUE2EndpointURL: ldap://ce02.grid.nchc.org.tw:2135/Mds-Vo-Name=local,o=grid
        GLUE2EndpointURL: ldap://ce02.grid.nchc.org.tw:2135/Mds-Vo-Name=resource,o=grid
        GLUE2EndpointURL: ldap://ce02.grid.nchc.org.tw:2135/o=glue
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: https://ce02.grid.nchc.org.tw:60000/arex
        GLUE2EndpointURL: gsiftp://ce02.grid.nchc.org.tw:2811/jobs


# Ref:
* [EGI publish](https://wiki.egi.eu/wiki/MAN01_How_to_publish_Site_Information): Site/Resource BDII.
* See [List of GOCDB service](https://wiki.egi.eu/wiki/GOCDB/Input_System_User_Documentation)
* [Old paper about BDII](http://cds.cern.ch/record/865688/files/p723.pdf)


# General CE install
* yum install lcas-plugins* lcmaps-plugins-*
* Modify /etc/lcas /etc/lcmaps

# ARC6 on C7
* `yum install bdii bdii-config-site emi-bdii-site glite-info-static` and config Site-BDII
* Enable and set default ARC runtime env: `arcctl rte default ENV/GLITE ENV/PROXY`
* Runtime env  `/usr/share/arc/rte/ENV/GLITE`:

```
#!/bin/sh
## SE related
export DPM_HOST=se01.grid.nchc.org.tw
export DPNS_HOST=se01.grid.nchc.org.tw
export LCG_GFAL_INFOSYS="bdii.grid.sinica.edu.tw:2170,lcg-bdii.cern.ch:2170"
export VO_CMS_SW_DIR=/cvmfs/cms.cern.ch
## Condor
###export RUNTIME_ENABLE_MULTICORE_SCRATCH=1  ## Seem to be a default since 2016...
## for the UUGS ticket https://ggus.eu/index.php?mode=ticket_info&ticket_id=140913
export GLOBUS_LOCATION=/
```
* Add the following into ENV/PROXY. And `arcctl rte enable` them
```
export VO_ENMR_EU_SW_DIR=/cvmfs/wenmr.egi.eu
```


