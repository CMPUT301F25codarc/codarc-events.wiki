<h1> Meeting Minutes 4</h1>

<p><strong>Date:</strong> (28th October, 2025)<br>
<strong>Attendees:</strong> Everyone (Subhan, Salman, Timothy, Aurko, Junayed, Phu)</p>

<hr>

<h2> Feedback for Part 2</h2>
<ul>
  <li>Break down the user stories into smaller, more detailed parts.</li>
  <li>Add <strong>arrows and buttons</strong> to the <strong>storyboard diagrams</strong> for better clarity.</li>
  <li>Ensure storyboards and all related diagrams are updated and corrected.</li>
  <li>Add <strong>9 abstract CRC cards</strong> to the wiki for all classes.</li>
  <li>Submission format must follow a <strong>well-organized wiki structure</strong>:
    <ul>
      <li>Not every class needs to be separated, but <strong>each responsibility</strong> should appear in the wiki.</li>
      <li>Responsibilities in the wiki must match <strong>class names</strong> in the code.</li>
    </ul>
  </li>
  <li>For event cards, only create <strong>one storyboard</strong> for “Event” — merge “Event” and “Event Cards.”</li>
  <li>The <strong>Event class</strong> should track all event details (only one instance needed).</li>
  <li>Combine related <strong>queries</strong> in a single Java file.</li>
  <li>Implement <strong>backend logic</strong> for admin delete confirmation.</li>
  <li>Write <strong>JavaDocs</strong> while coding.</li>
  <li><strong>Model classes</strong> must match the database schema.</li>
</ul>

<hr>

<h2> Planning and Design Notes</h2>
<ul>
  <li>Plan how <strong>collections and relationships</strong> work together before coding.</li>
  <li>Avoid redundant files, inconsistent naming, or overlapping classes.</li>
  <li>Ensure the database tracks:
    <ul>
      <li>Who joined</li>
      <li>Who cancelled</li>
      <li>Who is still active</li>
      <li>Who was selected</li>
    </ul>
  </li>
  <li>Decide which component keeps track of what information.</li>
  <li>Hold a <strong>group meeting</strong> using <strong>draw.io</strong> for planning and traceability.</li>
  <li><strong>User</strong> class has a <strong>composition relationship</strong> with <strong>Organizer</strong> and <strong>Entrant</strong>:
    <ul>
      <li>User doesn’t store all data directly but has access to both roles.</li>
    </ul>
  </li>
</ul>

<hr>

<h2> Firebase and Testing</h2>
<ul>
  <li>Firestore database is set up under a member’s credit card.</li>
  <li>Each <strong>model class</strong> must include relevant <strong>unit tests</strong> for core functionality.</li>
</ul>

<hr>

<h2> Sprint Planning for the Week</h2>
<table>
  <thead>
    <tr>
      <th>Member</th>
      <th>Task</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Timothy</strong></td>
      <td> Update Meeting Minutes and story boards, Organizer's View Entrant Logic, View Entrant Page and xml, Pair programming with Junayed(Joining and Leaving list logic ) and Aurko</td>
    </tr>
    <tr>
      <td><strong>Junayed</strong></td>
      <td>Update Storyboards, Profile Creation Page , Organizer's lottery connection with View Entrants Page, Run lottery logic, Implement Entrant Waitlist Count and Lottery Info Popup (US 01.04.05 & 01.04.05) Pair programming with Timothy(Joining and Leaving list logic) and Aurko </td>
    </tr>
    <tr>
      <td><strong>Aurko</strong></td>
      <td>Update Storyboards, Organizer Notifying Chosen Entrants, Organizer Sampling Attendees, Notifications page, Notifications for Entrants, Entrant Accepting Invitation, Entrant Declining Invitation, Pair programming with Junayed and Timothy </td>
    </tr>
    <tr>
      <td><strong>Subhan</strong></td>
      <td>Code base creation, Firebase Setup, Merging Individual PRs, Entrant logic</td>
    </tr>
    <tr>
      <td><strong>Salman</strong></td>
      <td>Initial User Stories, code reviews, Event logic </td>
    </tr>
    <tr>
      <td><strong>Phu</strong></td>
      <td>CRC cards correction and Writing Tests</td>
    </tr>
  </tbody>
</table>

<hr>

<h2> Summary of Activities</h2>
<ul>
  <li>Prepare and finalize <strong>CRC Cards</strong></li>
  <li>Update and refine <strong>Storyboards</strong></li>
  <li>Hold a <strong>planning meeting</strong> to clarify workflows</li>
  <li>Begin <strong>coding phase</strong> once structure and relationships are finalized</li>
</ul>
