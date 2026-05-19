

# Source
The github repository that is the source for this reference information can be found [here](https://github.com/DonorDrive/PublicAPI)



# Donations
[API Page](https://github.com/DonorDrive/PublicAPI/blob/master/resources/donations.md)

Donations associated with an Event, Participant, or Team.

## Endpoints

Default `orderBy`: `createdDateUTC DESC`

### Collection Endpoints

| Path                                          | Return Type | Notes                                                                                                               |
|-----------------------------------------------|-------------|---------------------------------------------------------------------------------------------------------------------|
| `/api/events/{eventID}/donations`             | `array`     | To find `{eventID}`, visit your Event's Fundraising Page. Look for the `&eventID=` URL parameter.                   |
| `/api/participants/{participantID}/donations` | `array`     | To find `{participantID}`, visit your Participant's Fundraising Page. Look for the `&participantID=` URL parameter. |
| `/api/teams/{teamID}/donations`               | `array`     | To find `{teamID}`, visit your Team's Fundraising Page. Look for the `&teamID=` URL parameter.                      |

### Individual Donation Endpoints

| Path                                                       | Return Type | Notes                            |
|------------------------------------------------------------|-------------|----------------------------------|
| `/api/participants/{participantID}/donations/{donationID}` | `object`    | Retrieve a single donation by ID |
| `/api/teams/{teamID}/donations/{donationID}`               | `object`    | Retrieve a single donation by ID |

### URL Aliases

You can use URL aliases instead of numeric IDs in any of these endpoints:

```
# Using numeric IDs
GET /api/1.6/events/605/donations
GET /api/1.6/participants/12345/donations
GET /api/1.6/teams/8775/donations

# Using URL aliases
GET /api/1.6/events/marathon-2024/donations
GET /api/1.6/participants/johns-page-2024/donations
GET /api/1.6/teams/awesome-team-2024/donations
```

## Response

### Collection Endpoints

The collection endpoints (`/donations`) return an array of donation objects.

### Individual Donation Endpoints

The individual donation endpoints (`/donations/{donationID}`) return a single donation object with the same structure as the objects in the collection response.

### Example

```json
[
  {
    "displayName": "Friendly Donor",
    "participantID": 4024,
    "amount": 10,
    "donorID": "EB8610A3FC435D58",
    "avatarImageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "createdDateUTC": "2019-10-30T18:01:18.513+0000",
    "eventID": 581,
    "teamID": 5074,
    "donationID": "DF4E676D0828A8D5",
    "links": {
            "recipient": "https://testdrive.donordrive.com/index.cfm?fuseaction=donorDrive.participant&participantID=4024",
            "donate": "https://testdrive.donordrive.com/index.cfm?fuseaction=donorDrive.donate&participantID=4024"
        },
    "isRegFee": false,
    "recipientName": "Jane Participant",
    "recipientImageURL": "https://testdrive.donordrivecontent.com/try/images/$avatars$/constituent_8672DB7B-CE87-F677-6260FF8F15074828.jpg",
    "message": null,
    "activityPledgeUnitAmount": 10.00,
    "activityPledgeMaxAmount": 1000.00
  },
  {
    "displayName": "Jane Participant",
    "participantID": 4024,
    "amount": 10,
    "donorID": "DC3A81BE19445E15",
    "isRegFee": false,
    "avatarImageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "createdDateUTC": "2019-10-28T16:02:42.583+0000",
    "eventID": 581,
    "teamID": 5074,
    "donationID": "F491FB1141299348",
    "links": {
            "recipient": "https://testdrive.donordrive.com/index.cfm?fuseaction=donorDrive.participant&participantID=4024",
            "donate": "https://testdrive.donordrive.com/index.cfm?fuseaction=donorDrive.donate&participantID=4024"
        },
    "incentiveID": "213F6CC8-9CFE-C59F-C3FE158798AFA7B1",
    "recipientName": "Jane Participant",
    "recipientImageURL": "https://testdrive.donordrivecontent.com/try/images/$avatars$/constituent_8672DB7B-CE87-F677-6260FF8F15074828.jpg",
    "message": null,
    "donorIsRecipient": true
  },
  {
    "displayName": "The Donation Foundation",
    "participantID": 4024,
    "amount": 100,
    "isRegFee": false,
    "donorID": "03F279F2BF01283D",
    "avatarImageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "createdDateUTC": "2019-10-26T15:26:13.290+0000",
    "eventID": 581,
    "teamID": 5074,
    "donationID": "3FF734E8C1657F6C",
    "links": {
            "recipient": "https://testdrive.donordrive.com/index.cfm?fuseaction=donorDrive.participant&participantID=4024",
            "donate": "https://testdrive.donordrive.com/index.cfm?fuseaction=donorDrive.donate&participantID=4024"
        },
    "recipientName": "Jane Participant",
    "recipientImageURL": "https://testdrive.donordrivecontent.com/try/images/$avatars$/constituent_8672DB7B-CE87-F677-6260FF8F15074828.jpg",
    "message": null
  }
]
```

### Fields

| Field                      | Type      | Description                                                                   | Guaranteed | Filterable | Notes                                                                                                                                      |
|----------------------------|-----------|-------------------------------------------------------------------------------|------------|------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `activityPledgeMaxAmount`  | `float`   | The maximum amount pledged for an activity pledge                             | No         | No         |                                                                                                                                            |
| `activityPledgeUnitAmount` | `integer` | The amount pledged per activity unit                                          | No         | No         |                                                                                                                                            |
| `amount`                   | `float`   | The amount of this Donation                                                   |            | Yes        | Dependent on privacy settings dictated by the Donor                                                                                        |
| `avatarImageURL`           | `string`  | The URL for the avatar image associated with the Donor                        | Yes        | Yes        |                                                                                                                                            |
| `createdDateUTC`           | `date`    | The date (in UTC) this Donation was created                                   | Yes        | Yes        | ISO-8601 format                                                                                                                            |
| `displayName`              | `string`  | The Donor's name                                                              |            | Yes        | Dependent on privacy settings dictated by the Donor                                                                                        |
| `donationID`               | `string`  | The unique ID of this Donation                                                | Yes        | Yes        |                                                                                                                                            |
| `donorID`                  | `string`  | The unique ID of the Donor                                                    |            | Yes        | Dependent on privacy settings dictated by the Donor                                                                                        |
| `donorIsRecipient`         | `boolean` | `true` if the donor is the same constituent as the recipient                  | No         | No         | Dependent on privacy settings dictated by the Donor                                                                                        |
| `eventID`                  | `integer` | The ID of the Event this Donor is associated with                             | Yes        | Yes        |                                                                                                                                            |
| `incentiveID`              | `string`  | The ID of the Fundraiser Incentive associated to this Donation                |            | Yes        |                                                                                                                                            |
| `isRegFee`                 | `boolean` | `true` if the donation is a registration fee                                  | No         | No         |                                                                                                                                            |
| `links`                    | `object`  | An object containing related resources                                        | No         | No         | `recipient`: The URL for this recipient's (Event, Participant, Team) Fundraising Page<br />`donate`: The donation URL for this Participant |
| `message`                  | `string`  | The message from the Donor                                                    | Yes        | No         | Dependent on privacy settings dictated by the Donor                                                                                        |
| `participantID`            | `integer` | The ID of the Participant associated to this Donation                         |            | Yes        | Participant Donations only                                                                                                                 |
| `recipientName`            | `string`  | The name of the event, Participant, or Team the received the donation         | Yes        | No         |                                                                                                                                            |
| `recipientImageURL`        | `string`  | The URL for the avatar image associated with this Event, Participant, or Team | Yes        | No         |                                                                                                                                            |
| `teamID`                   | `integer` | The ID of the Team associated to this Donation                                |            | Yes        | Team Participant Donations and Team Donations only                                                                                         |



# Donors

[API Page](https://github.com/DonorDrive/PublicAPI/blob/master/resources/donors.md)
Donors associated with an Event, Participant, or Team.

## Endpoints

Default `orderBy`: `modifiedDateUTC DESC`

| Path                                       | Return Type | Notes                                                                                                               |
|--------------------------------------------|-------------|---------------------------------------------------------------------------------------------------------------------|
| `/api/events/{eventID}/donors`             | `array`     | To find `{eventID}`, visit your Event's Fundraising Page. Look for the `&eventID=` URL parameter.                   |
| `/api/participants/{participantID}/donors` | `array`     | To find `{participantID}`, visit your Participant's Fundraising Page. Look for the `&participantID=` URL parameter. |
| `/api/teams/{teamID}/donors`               | `array`     | To find `{teamID}`, visit your Team's Fundraising Page. Look for the `&teamID=` URL parameter.                      |

### URL Aliases

You can use URL aliases instead of numeric IDs in any of these endpoints:

```
# Using numeric IDs
GET /api/1.6/events/605/donors
GET /api/1.6/participants/12345/donors
GET /api/1.6/teams/8775/donors

# Using URL aliases
GET /api/1.6/events/marathon-2024/donors
GET /api/1.6/participants/johns-page-2024/donors
GET /api/1.6/teams/awesome-team-2024/donors
```

## Response

The response from the `donors` endpoint is an array of donor objects.

### Example

```json
[
  {
    "displayName": "Friendly Donor",
    "donorID": "EB8610A3FC435D58",
    "avatarImageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "modifiedDateUTC": "2019-10-30T18:01:18.513+0000",
    "sumDonations": 3500,
    "numDonations": 13,
    "recipientImageURL": "https://testdrive.donordrivecontent.com/try/images/$avatars$/constituent_8672DB7B-CE87-F677-6260FF8F15074828.jpg"
  },
  {
    "displayName": "Barnabas Jungleham",
    "donorID": "C650B80FC37D7464",
    "avatarImageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "modifiedDateUTC": "2019-10-14T15:35:27.370+0000",
    "sumDonations": 30,
    "numDonations": 1,
    "recipientImageURL": "https://testdrive.donordrivecontent.com/try/images/$avatars$/constituent_8672DB7B-CE87-F677-6260FF8F15074828.jpg"
  },
  {
    "displayName": "Kimberly Jalapeno",
    "donorID": "63135F1FCCEABD47",
    "avatarImageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "modifiedDateUTC": "2019-10-07T18:36:00.343+0000",
    "sumDonations": 200,
    "numDonations": 4,
    "recipientImageURL": "https://testdrive.donordrivecontent.com/try/images/$avatars$/constituent_8672DB7B-CE87-F677-6260FF8F15074828.jpg"
  }
]
```

### Fields

| Field               | Type      | Description                                                                   | Guaranteed | Filterable | Notes                                                                 |
|---------------------|-----------|-------------------------------------------------------------------------------|------------|------------|-----------------------------------------------------------------------|
| `avatarImageURL`    | `string`  | The URL for the avatar image associated with the Donor                        | Yes        | Yes        |                                                                       |
| `displayName`       | `string`  | The Donor's name                                                              | Yes        |            | Changed: 1.3<br />Dependent on privacy settings dictated by the Donor |
| `donorID`           | `string`  | The unique ID of the Donor                                                    |            |            | Changed: 1.3<br />Dependent on privacy settings dictated by the Donor |
| `modifiedDateUTC`   | `date`    | The date (in UTC) this Donor last donated                                     | Yes        | Yes        | ISO-8601 format                                                       |
| `numDonations`      | `integer` | The number of Donations this Donor has made to the Participant or Team        | Yes        | Yes        |                                                                       |
| `recipientImageURL` | `string`  | The URL for the avatar image associated with this Event, Participant, or Team | Yes        | No         |                                                                       |
| `sumDonations`      | `float`   | The sum total of Donations this Donor has made to the Participant or Team     | Yes        | Yes        |                                                                       |


# Activity

Recent Activity associated with a Participant or Team.

## Endpoints

Default `orderBy`: `createdDateUTC DESC`

| Path                                         | Return Type | Notes                                                                                                               |
|----------------------------------------------|-------------|---------------------------------------------------------------------------------------------------------------------|
| `/api/events/{eventID}/activity`             | `array`     | To find `{eventID}`, visit your Event's Fundraising Page. Look for the `&eventID=` URL parameter.                   |
| `/api/participants/{participantID}/activity` | `array`     | To find `{participantID}`, visit your Participant's Fundraising Page. Look for the `&participantID=` URL parameter. |
| `/api/teams/{teamID}/activity`               | `array`     | To find `{teamID}`, visit your Team's Fundraising Page. Look for the `&teamID=` URL parameter.                      |

### URL Aliases

You can use URL aliases instead of numeric IDs in any of these endpoints:

```
# Using numeric IDs
GET /api/1.6/events/605/activity
GET /api/1.6/participants/12345/activity
GET /api/1.6/teams/8775/activity

# Using URL aliases
GET /api/1.6/events/marathon-2024/activity
GET /api/1.6/participants/johns-page-2024/activity
GET /api/1.6/teams/awesome-team-2024/activity
```

## Response

The response from the `activity` endpoint is an array of objects, with a maximum of 5, outlining the recent activity around the participant or team.

### Example

```json
[
  {
    "message": "Five Dollar Incentive",
    "amount": 5,
    "isIncentive": 1,
    "createdDateUTC": "2019-11-10T19:38:51.897+0000",
    "title": "Friendly Donor",
    "imageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "type": "donation"
  },
  {
    "amount": 15,
    "createdDateUTC": "2019-11-08T15:22:13.933+0000",
    "title": "Friendly Donor",
    "imageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "type": "donation"
  },
  {
    "amount": 10,
    "createdDateUTC": "2019-11-06T16:26:02.487+0000",
    "title": "Friendly Donor",
    "imageURL": "https://static.donordrive.com/clients/testdrive/img/avatar-constituent-default.gif",
    "type": "donation"
  },
  {
    "message": "Raised 100 dollars!",
    "createdDateUTC": "2019-11-06T16:25:01.530+0000",
    "title": "100 Club Badge",
    "imageURL": "http://assets.donordrive.com/try/images/$event508$/badge_2F7819D3_C019_3C7D_B9D716687CEEC0A5.png",
    "type": "participantBadge"
  },
  {
    "message": "Sent 25 donation invite emails!",
    "createdDateUTC": "2019-11-06T16:25:00.530+0000",
    "title": "Enthusiastic Participant Badge",
    "imageURL": "https://assets.donordrive.com/try/images/$event508$/badge_DCB0A883_BC0A_97DB_639B4D7BFDEC638E.png",
    "type": "participantBadge"
  }
]
```

### Fields

| Field            | Type      | Description                                                    | Guaranteed | Filterable | Notes                                           |
|------------------|-----------|----------------------------------------------------------------|------------|------------|-------------------------------------------------|
| `amount`         | `float`   | The amount of this Donation Activity                           |            | Yes        | For `donation` type Activity items              |
| `createdDateUTC` | `date`    | The date (in UTC) this Activity item was created               | Yes        | Yes        | ISO-8601 format                                 |
| `imageURL`       | `string`  | The URL for the image associated with the Activity item        | Yes        | Yes        |                                                 |
| `isIncentive`    | `boolean` | `true` if this donation claimed a Fundraiser or Team Incentive |            | Yes        | For `donation` type Activity items              |
| `message`        | `string`  | The message associated with the Activity item                  |            | Yes        |                                                 |
| `title`          | `string`  | The title associated with the Activity item                    |            | Yes        |                                                 |
| `type`           | `string`  | The type of Activity item                                      | Yes        | Yes        | `donation` or `participantBadge` or `teamBadge` |