# Introduction

The Glasnost data have been analyzed by "The Network is Aware" project at Syracuse University School of Information Studies and Delft University of Technology. Glasnost tests can identify the use of deep packet inspection techniques to throttle bit-torrent traffic.

You can find more information about that project at http://deeppacket.info. The page with Glasnost results and visualizations is here http://dpi.ischool.syr.edu/MLab-Data.html
## Data

You can download [here](http://homepage.tudelft.nl/r0d9v/glasnost_asn_monthly_to201004.txt) the aggregated statistics from the DPI Project and make your own visualization. Below, you can find a description of the data format.

If you are going to use the DPI data, we request:

* Credit to the DPI project (a reference to "The Network is Aware" project and link to http://deeppacket.info)
* Permission to display any visualizations developed using the data on http://deeppacket.info, with credit to the creator. 

Data Format

Each line contains:

`asn, yearmo, nobtm, btm_port, btm_protocol, inconclusive`

where:

* nobtm: number of tests (run from that ASN in that month), that are indicative of no bit-torrent manipulation (throttling or blocking) in place.
* btm_port: number of tests that are indicative of bit-torrent traffic manipulation. The traffic was identified by port numbers.
* btm_protocol: number of tests that are indicative of bit-torrent traffic manipulation. The traffic was identified by actual bit-torrent protocol headers.
* inconclusive: number of tests for which we cannot make any verdicts. 

Malformed tests are not included in these counts.
## Disclaimer

Disclaimers regarding the data:

The Glasnost test produces a false positive of up to 10% prior to August 2009, and around 5% after that. Thus it is not uncommon for ISPs who do not throttle bit-torrent to show a positive test result of 8-10% (prior to August 2009) or 4-5% (after August 2009).

The combination of false negatives and false positives means that results for ISPs with only a few tests may vary dramatically. For example, if there are only 2 tests a month and one is a false positive, the rate would be 50%. In general, the more tests that are run from a certain ISP, the more stable and accurate the results become for that ISP. For that reason we recommend that results for ISPs with less than 30 valid tests per quarter not be used. 