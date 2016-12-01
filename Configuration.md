# Configuration tree

```
conf
├── content_types
│   ├── blacklist
│   │   └── generics.example.yml
│   ├── tika
│   │   └── generics.example.yml
│   └── virustotal
│       └── generics.example.yml
├── keywords
│   ├── subjects.example.yml
│   └── targets.example.yml
├── spamscope.example.yml
├── templates
│   └── spamscope.json
└── whitelists
    └── generic.example.yml
```

# spamscope.example.yml

This is the main configuration file. It contains the configurations of all `spout` and `bolts`. The following example contains all the options that you can use. I will explain the main options, for the others ones you can read the inline comments.

Every section in configuration file is related to `bolts` and `spouts` and they have the same name.

```
# Spouts configurations
# Spout file on file system
files-mails:

    # Reload new mails after reload.mails analyzed
    reload.mails: 1000

    # Waiting new mails, sleep seconds
    waiting.sleep: 1

    # Post processing 
    post_processing:

        # move or remove mails?
        what: remove 
            
        # if move where
        where: /mnt/testing/spamscope/mails/moved

        # if failed move in where.failed
        where.failed: /mnt/testing/spamscope/mails/failed

    # Mailboxes
    mailboxes: 
        test: 
            mail_server: hostname
            # Trust string is used to get sender IP address from mail server.
            # More details: https://github.com/SpamScope/mail-parser/blob/v0.4.6/mailparser/__init__.py#L221
            trust_string: "test_trust_string"
            files_pattern: "*untroubled*"
            priority: 1
            path_mails: /path/mails1
        test1: 
            mail_server: hostname
            trust_string: "test1_trust_string"
            files_pattern: "*"
            priority: 2
            path_mails: /path/mails2

                
# Bolts configurations
# Phishing bolt configuration
phishing:
    lists:
        subjects: 
            # Suspect subjects
            # Example in conf/keywords/subjects.example.yml
            generic: /path/to/generic_subjects
            custom: /path/to/custom_subjects
        
        targets:
            # Keyword for every targets
            # Example in conf/keywords/targets.example.yml
            generic: /path/to/generic_targets
            custom: /path/to/custom_targets


tokenizer:
    # If True mails with same hash are filtered and not analyzed.
    # Only the body will not saved
    filter_mails: True

    # Max number of hashes saved for filter function
    maxlen_mails: 1000000

    # If True attachments with same hash are filtered and not analyzed.
    # Only hashes will be saved
    filter_attachments: True

    # Max number of hashes saved for filter function
    maxlen_attachments: 1000000


thug:
    todo: todo


# Attachments bolt configuration
attachments:
    content_types_blacklist:
        # All content types to remove from results
        # Example in content_types/blacklist/generic.example.yml
        generic: /path/to/generic_content_types
        custom: /path/to/custom_content_types

    tika:
        # Enable Tika but it's very slow:
        enabled: False

        path_jar: /path/to/tika_jar

        # Like parameter -Xmx of java application
        memory_allocation:

        # All content types to extract details
        # Example in content_types/tika/generic.example.yml
        valid_content_types:
            generic: /path/to/generic_content_types
            custom: /path/to/custom_content_types

    virustotal:
        enabled: False

        api_key: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

        # All content types to analyze with virustotal
        # Example in content_types/virustotal/generic.example.yml
        # Now is not active
        content_types_details:
            generic: /path/to/generic_content_types
            custom: /path/to/custom_content_types


# Urls handler body
urls-handler-body:
    whitelists:
        # Only second level domains to whitelisting
        # Example in conf/whitelists/generic.example.yml
        alexa:
            path: /path/to/alexa
            expiry: 2016-06-28T12:33:00.000Z # date ISO 8601 only UTC
        test1:
            path: /path/to/test1
            expiry:
        test2:
            path: /path/to/test2


# Urls handler attachments
urls-handler-attachments:
    whitelists:
        # Only second level domains to whitelisting
        # Example in conf/whitelists/generic.example.yml
        alexa:
            path: /path/to/alexa
            expiry: 2016-06-28T12:33:00.000Z # date ISO 8601 only UTC
        test1:
            path: /path/to/test1
            expiry:
        test2:
            path: /path/to/test2


# Output debug bolt configuration
output-debug:
    json.indent: 4
    output.path: /path/to/output


# Output Redis
#hosts:
#The hostname(s) of your Redis server(s). Ports may be specified on any
#hostname, which will override the global port config.
#If the hosts list is an array, it will pick one random host to connect to,
#if that host is disconnected it will then pick another.

#For example:
    #"127.0.0.1"
    #["127.0.0.1", "127.0.0.2"]
    #["127.0.0.1:6380", "127.0.0.1"]

#shuffle_hosts:
#Shuffle the host list during connection.

#port:
#The default port to connect on. Can be overridden on any host.

#db:
#The Redis database number.

#password:
#Password to authenticate with.  There is no authentication by default.

#reconnect_interval:
#Interval for reconnecting to failed Redis connections.

#max_retry:
#number of connect retries

#flush_size:
#max number of json to send in a bulk

#queue_name:
#name of Redis server list

output-redis:
    servers:
        hosts:
            - "localhost:6379"
            - "localhost:6380"
        shuffle_hosts: True
        port: 6379
        db: 0
        password:
        reconnect_interval: 1
        max_retry: 60
        flush_size: 50
        queue_name: spamscope


output-elasticsearch:
    servers:
        hosts:
            - "node1:9200"
            - "node2"

        # Prefix with dash '-'. SpamScope use a index for day
        index.prefix.mails: spamscope_mails-
        doc.type.mails: analysis

        index.prefix.attachments: spamscope_attachments-
        doc.type.attachments: analysis

        # max number of json to send in a bulk
        flush_size: 50
```

## files-mails
This part is related to the configuration of `files-mails` spout. This spout works with the mails on file system. The mails can be either on host or on a remote mount in `NFS`.

You can decide if **remove** or **move** mails in the **post_processing** section. In the last one case you must setting the **where** option.

In **mailboxes** section you can set your mails paths. I thought that you could have more mailboxes in more hosts:
  - **mail_server** is only a label, that it'll be in results
  - **files_pattern** is the pattern of file names
  - **priority** is the priority of elaboration. The priority number one is processed before that two. 
  - **path_mails** is the folder of mails for this mailbox.

You can add all mailboxes that you want.

All __files-mails__ configuration:

```
# Spout file on file system
files-mails:

    # Reload new mails after reload.mails analyzed
    reload.mails: 1000

    # Waiting new mails, sleep seconds
    waiting.sleep: 1

    # Post processing 
    post_processing:

        # move or remove mails?
        what: remove 
            
        # if move where
        where: /mnt/testing/spamscope/mails/moved

        # if failed move in where.failed
        where.failed: /mnt/testing/spamscope/mails/failed

    # Mailboxes
    mailboxes: 
        test: 
            mail_server: hostname
            # Trust string is used to get sender IP address from mail server.
            # More details: https://github.com/SpamScope/mail-parser/blob/v0.4.6/mailparser/__init__.py#L221
            trust_string: "test_trust_string"
            files_pattern: "*untroubled*"
            priority: 1
            path_mails: /path/mails1
        test1: 
            mail_server: hostname
            trust_string: "test1_trust_string"
            files_pattern: "*"
            priority: 2
            path_mails: /path/mails2
```

## phishing
This part is related to the configuration of `phishing` bolt.
We have two kinds of lists:
  - **subjects**: where you can put suspicious strings, that you can find in mail subjects
  - **targets**: where you can put suspicious strings grouped for targets. These strings will check all the others mail parts.

You can have more than one file for list.

__Subjects__ format example:

```
# Add suspect subjects with dash -

# keywords format:

# - word1 word2
# - word3
# - word4

# It's equal to:
# (word1 AND word2) OR word3 OR word4

- conferma
- bonifico
```

__Targets__ format example:

```
Google:
    - gmail
    - google drive

Amazon:
    - amazon
```


```
# Phishing bolt configuration
phishing:
    lists:
        subjects: 
            # Suspect subjects
            # Example in conf/keywords/subjects.example.yml
            generic: /path/to/generic_subjects
            custom: /path/to/custom_subjects

        targets:
            # Keyword for every targets
            # Example in conf/keywords/targets.example.yml
            generic: /path/to/generic_targets
            custom: /path/to/custom_targets
```