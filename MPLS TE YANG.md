
***

### MPLS-TE YANG Model.
Welcome to the IETF MPLS-TE YANG model wiki.
* MPLS-TE YANG meeting #2 Wednesday 12/10 @ 7:00pm EST
* Project page: http://ietf-mpls-yang.github.io/te/

### Meetings:
#### Meeting 2
##### Meeting Summary
* team progressed with TE link data model
   1. In addition to the reference models (non-final), the following models were created and checked-in:
     - ietf-mpls-te.yang
     - ietf-mpls-te-types.yang
     - ietf-mpls-te-rsvp.yang

* Work-in-progress for TE link model was discussed
    * Base MPLS-TE link data reperesentation to be added in ietf-mpls-te.yang
    * RSVP-TE specific link data extensions to be added in ietf-mpls-te-rsvp.yang
    * Common grouping to go in iet-mpls-te-types.yang. Other models can import and reuse.

* Team to review the checked-in of the models above and make modifications as needed.
  - to discuss changes/additions in next meeting

* Discussed possibility of having the top of the MPLS-TE tree off a routing instance

* Tools
  - to use github syntax highlighted diff feature https://github.com/blog/1932-syntax-highlighted-diffs
  - to use github to add comments inline into the new diffs
  - to use github to report issues and notify

* Next steps/AIs:
  - Team: to review/add/update link data node in the model
          Pavan will share comments.

* To use if-feature for vendor specific supported features
  - xufeng.liu@ericsson.com to report if-feature can still be used with choice/case

* RSVP Yang model
  - The point of defining RSVP groupings and an RSVP (non-TE) YANG model was discussed
    a. Need to be able to enable RSVP on interface for non-TE (e.g. IPv4 flows)
    b. May require defining module in ietf-rsvp.yang. Module ietf-mpls-te-rsvp.yang can import
		
* AIs: to send email to alias and ask for WG-chair's thoughts on expanding scope to include ietf-rsvp.yang module

### Meetings:
#### Meeting 1 - Thursday 12/4
##### Meeting Summary
Attendees:
Santosh Esale <sesale@juniper.net>; Rakesh Gandhi (rgandhi) <rgandhi@cisco.com>; Robert Sawaya (rsawaya) <rsawaya@cisco.com>; Matt Hartley (mhartley) <mhartley@cisco.com>; lizhenbin@huawei.com <lizhenbin@huawei.com>; zengxinzong@huawei.com <zengxinzong@huawei.com>; xufeng.liu@ericsson.com <xufeng.liu@ericsson.com>; dhruv.dhody@huawei.com <dhruv.dhody@huawei.com>; Vero Zheng <vero.zheng@huawei.com>; Sam Aldrin <aldrin.ietf@gmail.com>; Vishnu Pavan Beeram <vbeeram@juniper.net>; jescia.chenxia@huawei.com <jescia.chenxia@huawei.com>; Zafar Ali (zali) <zali@cisco.com>; Lou Berger <lberger@labn.net>; George Swallow (swallow) <swallow@cisco.com>; Shah, Himanshu <hshah@ciena.com>; VICTOR LOPEZ ALVAREZ <victor.lopezalvarez@telefonica.com>

A group of us (from above) met on Thursday 12/4 for the first time to discuss MPLS TE YANG model. Below are minutes/notes. Next meeting is scheduled for next Wednesday 12/10.

* Next steps/AIs:
    - Team: to check-in all existing YANG models to GitHub: https://github.com/ietf-mpls-yang/te
    - Team: phase 1 to tackle links and link attributes for phase 1
       * team to communicate proposed attributes over email.
       * in-progress model for TE links will be discussed next week
    - Team: to use email to send proposals
    - Tarek: to send an email with minutes to the WG group
       * include invitations for next meetings
    - Tarek: to schedule weekly meeting for next wednesday onwards
 
Recording of meeting @
https://cisco.webex.com/ciscosales/lsr.php?RCID=7a824854ae304230ab579f6977974239 


#### Meeting minutes/Notes:
* Meeting organization/time (do we need to meet more often?)
    * Meet weekly,
    * OK to keep Thursday 7:00pm EST
    * Poll for next weekly meeting Wednesday 7:00pm EST
    * Consideration for holidays

* Scope of our work:
    * MPLS TE YANG model:
        TE base yang types
        TE base yang model
        RSVP-TE extensions to TE base yang model
    * MPLS Tunnels/links: Config, operational/state, notification, rpcs
    * Topology (proposal to handle in another effort in TEAS)

* Do we need an alias to communicate/send queries?
    * use mpls WG alias as long as manageable (not noisy)
    * may create another alias to use too

* Agree on tools/process:
    * repository in GitHub: https://github.com/ietf-mpls-yang/te
        * check-in all yang models to date:
            * tagged iet-mpls-te-(1/2/3).yang
        * create ietf-mpls-te.yang
            * to include sanitized/agreed data model to be presented at IETF
        * create common draft draft-common-mpls-te-yang-model
    * review/commit process?
        * Need to converge

* Divide the work into phases
    * ph1: TE Links:
        link attributes (local TE links)
        - Admin Groups, Extended Admin Groups (config)
        - SRLGs (config)
        - local/remote identifiers (config)
        - reservable bandwidth (config)
            - RSVP per interface properties
            - etc.
        - CAC (state) -- LSPs admitted on the link

    * ph2: TE Tunnels:
    * ph3: TE LSPs
    * ph4: TE Globals/templates properties

* Revisit MPLS Yang module(s) hierarchy. Proposal:
```
+ ietf-mpls-base-types.yang
       |
       + -- ietf-mpls-ldp-types.yang (imports mpls-base-types)
       + -- ietf-mpls-te-types.yang  (imports mpls-base-types)
       + -- ietf-mpls-te-pce-types.yang  (imports mpls-base-types)
       + -- etc.
+ ietf-mpls-base.yang
     + -- ietf-mpls-te-base.yang (augments ietf-mpls-base.yang)
              + -- ietf-mpls-te-rsvp.yang (augments ietf-mpls-te-base.yang)
              + -- ietf-gmpls-te.yang (augments ietf-mpls-te-base.yang ? augments ietf-mpls-te-rsvp.yang, both ?)
                    - encoding types (PSC, LSC, FSC, etc.)?
                    - OTN/Optical
+ ietf-mpls-oam
    - the MPLS OAM YANG model (to augment MPLS-TE model whenever needed)
```

- Where does MPLS data plane YANG state sit?
    - In respective MPLS Yang models — identified with data plane distinguisher (?)
    - data/control plane state and data plane state may not be in sync always (e.g. in transient post FRR)

### How to pull
You can download the yang code in a tar ball or zip bundle:

* [Tarball](https://github.com/ietf-mpls-yang/te/tarball/master)
* [Zip](https://github.com/ietf-mpls-yang/te/zipball/master)


```
$ cd your_repo_root/repo_name
$ git fetch origin
$ git checkout gh-pages
```