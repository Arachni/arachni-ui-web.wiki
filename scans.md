# Scans

* <a href="#Tables">Tables</a>
* <a href="#Groups">Groups</a>
  * <a href="#Groups-Filtering">Filtering</a>
* <a href="#Scan-details">Scan details</a>
  * <a href="#Scan-details-Views">Views</a>
      * <a href="#Scan-details-Views-Default">Default</a>
      * <a href="#Scan-details-Views-With-comments">With comments</a>
      * <a href="#Scan-details-Views-Default-With-charts">With charts</a>
  * <a href="#Scan-details-Issues">Issues</a>
      * <a href="#Scan-details-Issues-Issue-details">Issue details</a>
          * <a href="#Scan-details-Issues-Issue-details-Technical-details">Technical details</a>
          * <a href="#Scan-details-Issues-Issue-details-Discussion">Discussion</a>
          * <a href="#Scan-details-Issues-Issue-details-Verification">Verification</a>
          * <a href="#Scan-details-Issues-Issue-details-Remediation">Remediation</a>
          * <a href="#Scan-details-Issues-Issue-details-Review">Review</a>
          * <a href="#Scan-details-Issues-Issue-details-Timeline">Timeline</a>

[![Scans](/images/scan_index.png)](/images/scan_index.png)

The index page of the scans section displays scans and groups which are available to you.

## Tables

[![Scan tables](/images/scan_index_tables.png)](/images/scan_index_tables.png)

The scan tables are categorized in tabs:

* **Yours**: These are scans which you own (i.e. you have have started) and you can:
  * View details ([[/images/scan_index_show_button.png]])
  * Pause/Resume ([[/images/scan_index_pause_button.png]]/[[/images/scan_index_resume_button.png]])
  * Stop ([[/images/scan_index_stop_button.png]])
  * Update group memberships ([[/images/scan_index_groups_button.png]])
  * Share ([[/images/scan_index_share_button.png]])
* **Shared**: These are scans which are owned by someone else and their owner
    decided to shared them with you.
  * View details ([[/images/scan_index_show_button.png]])
* **Other's**: This is a privilledged tab and is only visible to administrators.
    It lists every scan running on the system which is not a member of the first
    2 categories.

## Groups

[![Scan groups](/images/scan_index_groups.png)](/images/scan_index_groups.png)

Groups serve as scan containers which can be shared with other users thus allowing you
to organize and collaborate on scans with ease. Scans and Users can belong to multiple
groups.

You can treat them as projects (for keeping all scans for a specific website together),
assignments (assigning users to monitor/review scans for a certain client) or just keeping
things tidy and making filtering/management easier.

Like Scans, Groups are divided in 3 categories:

* **Yours**
* **Shared**
* **Other's**

### Filtering

[![Selected scan group](/images/scan_index_group_show.png)](/images/scan_index_group_show.png)

Selecting a group filters which scans appear on the tables.

## Scan details

### Views

The view of the scan details/monitoring page can be adjusted (to a small extent) to show you the
info you feel more comfortable with.

#### Default

[![Scan details](/images/scan_show.png)](/images/scan_show.png)

The default view consists of the progress bar, some controls, scan statistics and the issues table.

#### With comments

[![Scan details](/images/scan_show_comments.png)](/images/scan_show_comments.png)

Users can comment on scans which are accessible to them.

However, comments are hidden by default and to change their visibility status you will need to
use the relevant controls on the sidebar on the left.

#### With charts

[![Scan details](/images/scan_show_charts.png)](/images/scan_show_charts.png)

Everybody likes charts but they take too much space away from data which are much more
useful, thus, if you want to see some relatively pretty charts you will have to alter their
visibility status (as with the comments above) using the controls on the left.

### Issues

[![Scan details](/images/scan_show_issues.png)](/images/scan_show_issues.png)

The issues table shows you what issues the scan has found thus far, along with some basic
information about them.

For more details you'll have to click on an issue's name, for a brief description you can
click on a table row and the rao will expand revealing the issue's description.

To make issue reviews easier, the issues table is separated into categories based on the
review status of the issues it lists. As usual, the categories are presented as tabs:

* **All** -- All issues.
* **Fixed** -- Issues which have been marked as fixed (by either a user or a scan revision,
  more on scan revisions later).
* **Verified** -- Issues which have been explicitly marked as legit by a user.
* **Pending verification** -- Issues which have been marked as requiring manual verification
  (either by a user or the scanner)..
* **False positives** -- Issues which have been marked as false positives by a user.
* **Awaiting review** -- Issues which don't belong to any of the above categories
  (except for **All**).

### Issue details

Issues can be overviewed, discussed, reviewed and have their history inspected; because of that, the
issue display page is split into sections:

#### Technical details

This section shows exactly what its title suggests.

[![Issue details](/images/issue_show_technical_details_1.png)](/images/issue_show_technical_details_1.png)
[![Issue details](/images/issue_show_technical_details_2.png)](/images/issue_show_technical_details_2.png)

#### Discussion

Like Scans, Issues can be discussed by allowing users to comment on them.

[![Issue details](/images/issue_show_discussion.png)](/images/issue_show_discussion.png)

#### Verification

This section shows the manual verification steps one followed to prove that the issue indeed exists.

_Only appears when the issue has been reviewed accordingly._

[![Issue details](/images/issue_show_verification.png)](/images/issue_show_verification.png)

#### Remediation

This section shows the steps one should follow to fix the issue.

_Only appears when the issue has been reviewed accordingly._

[![Issue details](/images/issue_show_remediation.png)](/images/issue_show_remediation.png)

#### Review

Allows for some basic review options like marking an issue as fixed, false positive, verified etc.

_This review status will be reflected in the Scan's issues table._

[![Issue details](/images/issue_show_review.png)](/images/issue_show_review.png)

#### Timeline

Lists changes to the Issue's review status.

[![Issue details](/images/issue_show_timeline.png)](/images/issue_show_timeline.png)
