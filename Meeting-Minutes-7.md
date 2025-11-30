<h1>Meeting Minutes 7</h1>

<p><strong>Attendees:</strong> Timothy, Aurko, Junayed, Salman, Phu, Subhan</p>
<p><strong>Sprint / TA Meeting</strong></p>

<hr>

<h2>Sprint Planning</h2>

<ul>
  <li>
    <strong>Phu:</strong>
    <ul>
      <li><strong>Done:</strong> Unit tests for Model and Controller classes, fixing intent tests with Firebase issues.</li>
      <li><strong>To do:</strong> More unit tests for Model and Controller classes, continue fixing intent tests and Firebase issues.</li>
    </ul>
  </li>

  <li>
    <strong>Aurko:</strong>
    <ul>
      <li><strong>Done:</strong> QR code implementation, XML work.</li>
      <li><strong>To do:</strong> Remaining user stories related to QR and associated flows.</li>
    </ul>
  </li>

  <li>
    <strong>Timothy:</strong>
    <ul>
      <li><strong>Done:</strong> Fixed code callback issues, implemented History page.</li>
      <li><strong>To do:</strong> Javadocs, meeting minutes, assist with remaining tasks as needed.</li>
    </ul>
  </li>

  <li>
    <strong>Junayed:</strong>
    <ul>
      <li><strong>Done:</strong> QR code work, UI parts.</li>
      <li><strong>To do:</strong> Notifications, ExportCSV.</li>
    </ul>
  </li>

  <li>
    <strong>Subhan:</strong>
    <ul>
      <li><strong>Done:</strong> QR code, push notifications investigation, updating and adding images.</li>
      <li><strong>To do:</strong> Complete push notifications implementation.</li>
    </ul>
  </li>

  <li>
    <strong>Salman:</strong>
    <ul>
      <li><strong>Done:</strong> Admin features, filtering events, UML.</li>
      <li><strong>To do:</strong> Finalize UML and refine filtering behavior.</li>
    </ul>
  </li>
</ul>

<hr>

<h2>Push Notifications</h2>
<ul>
  <li>Investigate push notifications using <strong>Firebase Cloud Functions</strong>.</li>
  <li>
    When a document is added to the <code>notifications</code> collection:
    <ul>
      <li>Trigger a Cloud Function.</li>
      <li>Look up the corresponding user in the <code>user</code> collection.</li>
      <li>Use that information to send a notification.</li>
    </ul>
  </li>
  <li>
    <strong>FCM Token:</strong>
    <ul>
      <li>Identifies each app instance uniquely.</li>
      <li>Update the FCM token whenever a new app instance is created.</li>
      <li>Notifications are targeted using the FCM token.</li>
    </ul>
  </li>
  <li>
    <strong>Android setup:</strong>
    <ul>
      <li>App manifest must include required Firebase Messaging service entries and permissions.</li>
      <li>In the class that creates or receives the FCM token, receiving a notification should run the appropriate handling code.</li>
      <li>In <code>MainActivity</code>, when opened from a notification, check intent data and perform the associated navigation or logic.</li>
    </ul>
  </li>
</ul>

<hr>

<h2>Feature Notes</h2>

<ul>
  <li>
    <strong>Lottery behaviour:</strong>
    <ul>
      <li>Organizer manually runs the lottery after registration time expires.</li>
      <li>Show the lottery button only after the deadline has passed.</li>
    </ul>
  </li>
  <li>
    <strong>Event filtering:</strong>
    <ul>
      <li>Add filtering options by:
        <ul>
          <li>Location</li>
          <li>Keyword</li>
          <li>Start time</li>
          <li>End time</li>
        </ul>
      </li>
    </ul>
  </li>
  <li>
    <strong>Maps and Geolocation:</strong>
    <ul>
      <li>Focus on Maps integration as soon as possible.</li>
      <li>Follow the Google Cloud Maps API.</li>
    </ul>
  </li>
</ul>

<hr>

<h2>Summary</h2>
<ul>
  <li>Cloud Function to trigger on new notification documents.</li>
  <li>FCM token used to map notifications to specific devices.</li>
  <li>Notification channel to customize notification behavior on Android.</li>
</ul>

<hr>

<h2>Action Items</h2>
<ul>
  <li>Finalize and track sprint plan items for each team member.</li>
  <li>
    Implement push notification flow:
    <ul>
      <li>Cloud Function trigger on notification collection changes.</li>
      <li>FCM token storage and updates.</li>
      <li>Android notification handling, manifest configuration, and notification channels.</li>
    </ul>
  </li>
  <li>Implement manual lottery button that appears only after time expiry.</li>
  <li>Add event filtering by location, keyword, start time, and end time.</li>
  <li>Prioritize Maps integration using Google Cloud Maps API.</li>
</ul>
