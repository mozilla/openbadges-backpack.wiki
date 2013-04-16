In Open Badges, assertions are files that describe three things: who a badge was awarded to, what a badge means, and who issued the badge. In the current version of the OBI, when the assertion for an awarded badge is created, it links to the assertion files for both both the badge itself, and the issuing organization. Since issuing organizations and individual badges often repeat, this allows you to reuse those badge and issuer assertions.

## Assertion File Basics

Three separate files define an assertion, including:

### Badge Assertion

Contains information regarding a specific badge that was awarded to a user. This connects information about a user to information about the badge and who issued it.

Property | Description 
--------|-----------
Email | jane@awesome.com
Badge Image | The URL of a square image representing a badge. It's suggested that badge graphics have dimensions of 64x64px, 128x128px or 220x220px.
Evidence URL | The URL of the work that the recipient did to earn the achievement.

### Badge Class: Contains information about a badge and what it means. 

Property | Description 
--------|-----------
Name | The name of your badge
Description | A brief description of what the badge represents.
Image | The URL of a square image representing a badge. It's suggested that badge graphics have dimensions of 64x64px, 128x128px or 220x220px.
Criteria URL | A URL of the criteria for earning the achievement which applies to all users who are awarded the badge. If the badge represents an educational achievement, consider marking up this up with LRMI
Tags, A list of tags to describe the badge. These may be used by the backpack in the future to discover badges.
Alignment (optional) | List of objects describing which educational standards this badge aligns to, if any.

### Issuer Class: 

Property | Description 
--------|-----------
Name | The name of the institution or individual who awards the badge.
URL | The URL of the institution awarded the badge.
Description | A short description of the institution.
Email | The contact email address for someone at the institution.

## Assertion Files in Practice

Badge Assertion

```{
  "name": "Awesome Robotics Badge",
  "description": "For doing awesome things with robots that people think is pretty great.",
  "image": "https://example.org/robotics-badge.png",
  "criteria": "https://example.org/robotics-badge.html",
  "tags": ["robots", "awesome"],
  "issuer": "https://example.org/organization.json",
  "alignment": [
    { "name": "CCSS.ELA-Literacy.RST.11-12.3",
      "url": "http://www.corestandards.org/ELA-Literacy/RST/11-12/3",
      "description": "Follow precisely a complex multistep procedure when carrying out experiments, taking measurements, or performing technical tasks; analyze the specific results based on explanations in the text."
    },
    { "name": "CCSS.ELA-Literacy.RST.11-12.9",
      "url": "http://www.corestandards.org/ELA-Literacy/RST/11-12/9",
      "description": " Synthesize information from a range of sources (e.g., texts, experiments, simulations) into a coherent understanding of a process, phenomenon, or concept, resolving conflicting information when possible."
    }
  ]
}```


Badge Class

```{
  "name": "Awesome Robotics Badge",
  "description": "For doing awesome things with robots that people think is pretty great.",
  "image": "https://example.org/robotics-badge.png",
  "criteria": "https://example.org/robotics-badge.html",
  "tags": ["robots", "awesome"],
  "issuer": "https://example.org/organization.json",
  "alignment": [
    { "name": "CCSS.ELA-Literacy.RST.11-12.3",
      "url": "http://www.corestandards.org/ELA-Literacy/RST/11-12/3",
      "description": "Follow precisely a complex multistep procedure when carrying out experiments, taking measurements, or performing technical tasks; analyze the specific results based on explanations in the text."
    },
    { "name": "CCSS.ELA-Literacy.RST.11-12.9",
      "url": "http://www.corestandards.org/ELA-Literacy/RST/11-12/9",
      "description": " Synthesize information from a range of sources (e.g., texts, experiments, simulations) into a coherent understanding of a process, phenomenon, or concept, resolving conflicting information when possible."
    }
  ]
}```

Issuer Organization

```{ 
  "name": "An Example Badge Issuer",
  "image": "https://example.org/logo.png",
  "url": "https://example.org",
  "email": "steved@example.org",
  "revocationList": "https://example.org/revoked.json"
}```