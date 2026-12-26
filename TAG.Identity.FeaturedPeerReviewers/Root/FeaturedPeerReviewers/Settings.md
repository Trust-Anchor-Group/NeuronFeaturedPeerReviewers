Title: Featured Peer Reviewers
Description: Allows the operator to administer featured peer reviewers.
Author: Peter Waher
Date: 2023-05-10
Master: /Master.md
Cache-Control: max-age=0, no-cache, no-store
UserVariable: User
Privilege: Admin.Identity.FeaturedPeerReviewers
Login: /Login.md
Javascript: Settings.js
Javascript: /Events.js

========================================================================

Tools
=========

<button type="button" onclick="OpenPage('Apply.md')" class="posButton">Application Page</button>

========================================================================

Pending applications
--------------------------

<table>
<thread>
<tr>
<th rowspan="2"/>
<th colspan="5">Legal ID</th>
<th colspan="2">FullName</th>
<th colspan="2">Description</th>
<th></th>
</tr>
<tr>
<th>State</th>
<th>From</th>
<th>To</th>
<th>Country</th>
<th>Region</th>
<th>City</th>
<th>Area</th>
<th>Postal Code</th>
<th>Address</th>
<th></th>
</tr>
</thead>
<tbody id="Applications">
{{
foreach Reviewer in select * from FeaturedPeerReviewer where ApprovedForPublication=false do
(
	]]<tr id="((HtmlAttributeEncode(Reviewer.LegalId) ))_1">
<td rowspan="2"><img src="/FeaturedPeerReviewers/Images/((UrlEncode(Reviewer.LegalId ?? "").Replace("%40","@") )).webp" alt='Photo' width='((Reviewer.PhotoWidth))' height='((Reviewer.PhotoHeight))' /></td>
<td colspan="5"><a href="/ValidateLegalId.md?ID=((UrlEncode(Reviewer.LegalId) ))&Purpose=Reviewing%20application" target="_blank"><code>((MarkdownEncode(Reviewer.LegalId) ))</code></a></td>
<td colspan="2">((MarkdownEncode(Reviewer.FullName) ))</td>
<td colspan="2">((MarkdownEncode(Reviewer.Description) ))</td>
<td><button type="button" class="posButton" onclick="Accept('((HtmlAttributeEncode(Str(Reviewer.LegalId ?? "").Replace("\\","\\\\").Replace("'","\\'") ) ))')">Accept</button></td>
</tr>
<tr id="((HtmlAttributeEncode(Reviewer.LegalId) ))_2">
<td>`((Reviewer.State))`</td>
<td>((Reviewer.From.ToShortDateString();))</td>
<td>((Reviewer.To.ToShortDateString();))</td>
<td>((Reviewer.UseCountry?MarkdownEncode(Reviewer.Country):"\\*"))</td>
<td>((Reviewer.UseRegion?MarkdownEncode(Reviewer.Region):"\\*"))</td>
<td>((Reviewer.UseCity?MarkdownEncode(Reviewer.City):"\\*"))</td>
<td>((Reviewer.UseArea?MarkdownEncode(Reviewer.Area):"\\*"))</td>
<td>((Reviewer.UseZip?MarkdownEncode(Reviewer.Zip):"\\*"))</td>
<td>((Reviewer.UseAddress?MarkdownEncode(Reviewer.Address):"\\*"))</td>
<td><button type="button" class="negButton" onclick="Reject('((HtmlAttributeEncode(Str(Reviewer.LegalId ?? "").Replace("\\","\\\\").Replace("'","\\'") ) ))')">Reject</button></td>
</tr>
[[
)
}}
</tbody>
</table>

========================================================================

Featured Peer Reviewers
--------------------------

<table>
<thread>
<tr>
<th rowspan="2"/>
<th colspan="5">Legal ID</th>
<th colspan="2">FullName</th>
<th colspan="2">Description</th>
<th></th>
</tr>
<tr>
<th>State</th>
<th>From</th>
<th>To</th>
<th>Country</th>
<th>Region</th>
<th>City</th>
<th>Area</th>
<th>Postal Code</th>
<th>Address</th>
<th></th>
</tr>
</thead>
<tbody id="FeaturedReviewers">
{{
foreach Reviewer in select * from FeaturedPeerReviewer where ApprovedForPublication=true do
(
	]]<tr id="((HtmlAttributeEncode(Reviewer.LegalId) ))_1">
<td rowspan="2"><img src="/FeaturedPeerReviewers/Images/((UrlEncode(Reviewer.LegalId ?? "").Replace("%40","@") )).webp" alt='Photo' width='((Reviewer.PhotoWidth))' height='((Reviewer.PhotoHeight))' /></td>
<td colspan="5"><a href="/ValidateLegalId.md?ID=((UrlEncode(Reviewer.LegalId) ))&Purpose=Reviewing%20application" target="_blank"><code>((MarkdownEncode(Reviewer.LegalId) ))</code></a></td>
<td colspan="2">((MarkdownEncode(Reviewer.FullName) ))</td>
<td colspan="2">((MarkdownEncode(Reviewer.Description) ))</td>
<td></td>
</tr>
<tr id="((HtmlAttributeEncode(Reviewer.LegalId) ))_2">
<td>`((Reviewer.State))`</td>
<td>((Reviewer.From.ToShortDateString();))</td>
<td>((Reviewer.To.ToShortDateString();))</td>
<td>((Reviewer.UseCountry?MarkdownEncode(Reviewer.Country):"\\*"))</td>
<td>((Reviewer.UseRegion?MarkdownEncode(Reviewer.Region):"\\*"))</td>
<td>((Reviewer.UseCity?MarkdownEncode(Reviewer.City):"\\*"))</td>
<td>((Reviewer.UseArea?MarkdownEncode(Reviewer.Area):"\\*"))</td>
<td>((Reviewer.UseZip?MarkdownEncode(Reviewer.Zip):"\\*"))</td>
<td>((Reviewer.UseAddress?MarkdownEncode(Reviewer.Address):"\\*"))</td>
<td><button type="button" class="negButton" onclick="Delete('((HtmlAttributeEncode(Str(Reviewer.LegalId ?? "").Replace("\\","\\\\").Replace("'","\\'") ) ))')">Delete</button></td>
</tr>
[[
)
}}
</tbody>
</table>
