# Assignments

```ruby
~ ❯❯❯ cd git/mavenlink
~/g/mavenlink git:master ❯❯❯ bundle exec foreman run rake console
I, [2014-04-01T21:36:31.106827 #97129]  INFO -- : [Maven] Using **** token.
2.0.0-p247 :001 > Mavenlink::Assignment.scoped.all
I, [2014-04-01T21:36:43.606664 #97129]  INFO -- : [Maven] Started GET /assignments with {}
I, [2014-04-01T21:36:45.467193 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:36:45.484710 #97129]  INFO -- : {
  "assignments" => {
    "26003535" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:57:33-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003535",
               "story_id" => "41919645",
             "updated_at" => "2014-03-24T22:57:33-07:00"
    },
    "26003545" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T22:57:36-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003545",
               "story_id" => "41919645",
             "updated_at" => "2014-03-24T22:57:36-07:00"
    },
    "26003575" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:58:41-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003575",
               "story_id" => "41919035",
             "updated_at" => "2014-03-24T22:58:41-07:00"
    },
    "26003585" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T22:58:43-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003585",
               "story_id" => "41919035",
             "updated_at" => "2014-03-24T22:58:43-07:00"
    },
    "26003595" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:59:10-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003595",
               "story_id" => "41919005",
             "updated_at" => "2014-03-24T22:59:10-07:00"
    },
    "26003615" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:59:32-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003615",
               "story_id" => "41919115",
             "updated_at" => "2014-03-24T22:59:32-07:00"
    },
    "26003625" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T22:59:36-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003625",
               "story_id" => "41919115",
             "updated_at" => "2014-03-24T22:59:36-07:00"
    },
    "26003635" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:00:35-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003635",
               "story_id" => "41919105",
             "updated_at" => "2014-03-24T23:00:35-07:00"
    },
    "26003645" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:00:38-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003645",
               "story_id" => "41919105",
             "updated_at" => "2014-03-24T23:00:38-07:00"
    },
    "26003655" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:00:51-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003655",
               "story_id" => "41919165",
             "updated_at" => "2014-03-24T23:00:51-07:00"
    },
    "26003665" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:00:53-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003665",
               "story_id" => "41919165",
             "updated_at" => "2014-03-24T23:00:53-07:00"
    },
    "26003675" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:01:03-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003675",
               "story_id" => "41919185",
             "updated_at" => "2014-03-24T23:01:03-07:00"
    },
    "26003685" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:01:05-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003685",
               "story_id" => "41919185",
             "updated_at" => "2014-03-24T23:01:05-07:00"
    },
    "26003695" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:01:45-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003695",
               "story_id" => "41919195",
             "updated_at" => "2014-03-24T23:01:45-07:00"
    },
    "26003705" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:01:48-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003705",
               "story_id" => "41919195",
             "updated_at" => "2014-03-24T23:01:48-07:00"
    },
    "26003715" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:02:45-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003715",
               "story_id" => "41919685",
             "updated_at" => "2014-03-24T23:02:45-07:00"
    },
    "26003725" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:02:45-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003725",
               "story_id" => "41919685",
             "updated_at" => "2014-03-24T23:02:45-07:00"
    },
    "26327355" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:48:07-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327355",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T02:48:07-07:00"
    },
    "26327515" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:53:27-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327515",
               "story_id" => "42410825",
             "updated_at" => "2014-04-01T02:53:27-07:00"
    },
    "26327605" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:58:34-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327605",
               "story_id" => "42411125",
             "updated_at" => "2014-04-01T02:58:34-07:00"
    }
  },
        "count" => 91,
      "results" => [
    [ 0] {
       "id" => "26327605",
      "key" => "assignments"
    },
    [ 1] {
       "id" => "26327515",
      "key" => "assignments"
    },
    [ 2] {
       "id" => "26327355",
      "key" => "assignments"
    },
    [ 3] {
       "id" => "26003715",
      "key" => "assignments"
    },
    [ 4] {
       "id" => "26003725",
      "key" => "assignments"
    },
    [ 5] {
       "id" => "26003705",
      "key" => "assignments"
    },
    [ 6] {
       "id" => "26003695",
      "key" => "assignments"
    },
    [ 7] {
       "id" => "26003685",
      "key" => "assignments"
    },
    [ 8] {
       "id" => "26003675",
      "key" => "assignments"
    },
    [ 9] {
       "id" => "26003665",
      "key" => "assignments"
    },
    [10] {
       "id" => "26003655",
      "key" => "assignments"
    },
    [11] {
       "id" => "26003645",
      "key" => "assignments"
    },
    [12] {
       "id" => "26003635",
      "key" => "assignments"
    },
    [13] {
       "id" => "26003625",
      "key" => "assignments"
    },
    [14] {
       "id" => "26003615",
      "key" => "assignments"
    },
    [15] {
       "id" => "26003595",
      "key" => "assignments"
    },
    [16] {
       "id" => "26003585",
      "key" => "assignments"
    },
    [17] {
       "id" => "26003575",
      "key" => "assignments"
    },
    [18] {
       "id" => "26003545",
      "key" => "assignments"
    },
    [19] {
       "id" => "26003535",
      "key" => "assignments"
    }
  ]
}
[
  [ 0] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:58:34-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327605",
             "story_id" => "42411125",
           "updated_at" => "2014-04-01T02:58:34-07:00"
  },
  [ 1] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:53:27-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327515",
             "story_id" => "42410825",
           "updated_at" => "2014-04-01T02:53:27-07:00"
  },
  [ 2] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:48:07-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327355",
             "story_id" => "42410425",
           "updated_at" => "2014-04-01T02:48:07-07:00"
  },
  [ 3] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:02:45-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003715",
             "story_id" => "41919685",
           "updated_at" => "2014-03-24T23:02:45-07:00"
  },
  [ 4] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:02:45-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003725",
             "story_id" => "41919685",
           "updated_at" => "2014-03-24T23:02:45-07:00"
  },
  [ 5] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:01:48-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003705",
             "story_id" => "41919195",
           "updated_at" => "2014-03-24T23:01:48-07:00"
  },
  [ 6] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:01:45-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003695",
             "story_id" => "41919195",
           "updated_at" => "2014-03-24T23:01:45-07:00"
  },
  [ 7] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:01:05-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003685",
             "story_id" => "41919185",
           "updated_at" => "2014-03-24T23:01:05-07:00"
  },
  [ 8] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:01:03-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003675",
             "story_id" => "41919185",
           "updated_at" => "2014-03-24T23:01:03-07:00"
  },
  [ 9] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:00:53-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003665",
             "story_id" => "41919165",
           "updated_at" => "2014-03-24T23:00:53-07:00"
  },
  [10] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:00:51-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003655",
             "story_id" => "41919165",
           "updated_at" => "2014-03-24T23:00:51-07:00"
  },
  [11] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:00:38-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003645",
             "story_id" => "41919105",
           "updated_at" => "2014-03-24T23:00:38-07:00"
  },
  [12] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:00:35-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003635",
             "story_id" => "41919105",
           "updated_at" => "2014-03-24T23:00:35-07:00"
  },
  [13] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T22:59:36-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003625",
             "story_id" => "41919115",
           "updated_at" => "2014-03-24T22:59:36-07:00"
  },
  [14] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:59:32-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003615",
             "story_id" => "41919115",
           "updated_at" => "2014-03-24T22:59:32-07:00"
  },
  [15] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:59:10-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003595",
             "story_id" => "41919005",
           "updated_at" => "2014-03-24T22:59:10-07:00"
  },
  [16] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T22:58:43-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003585",
             "story_id" => "41919035",
           "updated_at" => "2014-03-24T22:58:43-07:00"
  },
  [17] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:58:41-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003575",
             "story_id" => "41919035",
           "updated_at" => "2014-03-24T22:58:41-07:00"
  },
  [18] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T22:57:36-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003545",
             "story_id" => "41919645",
           "updated_at" => "2014-03-24T22:57:36-07:00"
  },
  [19] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:57:33-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003535",
             "story_id" => "41919645",
           "updated_at" => "2014-03-24T22:57:33-07:00"
  }
]
2.0.0-p247 :002 > Mavenlink::Assignment.scoped.include(:assignee).all
I, [2014-04-01T21:37:54.065688 #97129]  INFO -- : [Maven] Started GET /assignments with {"include"=>"assignee"}
I, [2014-04-01T21:37:55.667523 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:37:55.674308 #97129]  INFO -- : {
  "assignments" => {
    "26003535" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:57:33-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003535",
               "story_id" => "41919645",
             "updated_at" => "2014-03-24T22:57:33-07:00"
    },
    "26003545" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T22:57:36-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003545",
               "story_id" => "41919645",
             "updated_at" => "2014-03-24T22:57:36-07:00"
    },
    "26003575" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:58:41-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003575",
               "story_id" => "41919035",
             "updated_at" => "2014-03-24T22:58:41-07:00"
    },
    "26003585" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T22:58:43-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003585",
               "story_id" => "41919035",
             "updated_at" => "2014-03-24T22:58:43-07:00"
    },
    "26003595" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:59:10-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003595",
               "story_id" => "41919005",
             "updated_at" => "2014-03-24T22:59:10-07:00"
    },
    "26003615" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T22:59:32-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003615",
               "story_id" => "41919115",
             "updated_at" => "2014-03-24T22:59:32-07:00"
    },
    "26003625" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T22:59:36-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003625",
               "story_id" => "41919115",
             "updated_at" => "2014-03-24T22:59:36-07:00"
    },
    "26003635" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:00:35-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003635",
               "story_id" => "41919105",
             "updated_at" => "2014-03-24T23:00:35-07:00"
    },
    "26003645" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:00:38-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003645",
               "story_id" => "41919105",
             "updated_at" => "2014-03-24T23:00:38-07:00"
    },
    "26003655" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:00:51-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003655",
               "story_id" => "41919165",
             "updated_at" => "2014-03-24T23:00:51-07:00"
    },
    "26003665" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:00:53-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003665",
               "story_id" => "41919165",
             "updated_at" => "2014-03-24T23:00:53-07:00"
    },
    "26003675" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:01:03-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003675",
               "story_id" => "41919185",
             "updated_at" => "2014-03-24T23:01:03-07:00"
    },
    "26003685" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:01:05-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003685",
               "story_id" => "41919185",
             "updated_at" => "2014-03-24T23:01:05-07:00"
    },
    "26003695" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:01:45-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003695",
               "story_id" => "41919195",
             "updated_at" => "2014-03-24T23:01:45-07:00"
    },
    "26003705" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:01:48-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003705",
               "story_id" => "41919195",
             "updated_at" => "2014-03-24T23:01:48-07:00"
    },
    "26003715" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-03-24T23:02:45-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003715",
               "story_id" => "41919685",
             "updated_at" => "2014-03-24T23:02:45-07:00"
    },
    "26003725" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4576975",
             "created_at" => "2014-03-24T23:02:45-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26003725",
               "story_id" => "41919685",
             "updated_at" => "2014-03-24T23:02:45-07:00"
    },
    "26327355" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:48:07-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327355",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T02:48:07-07:00"
    },
    "26327515" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:53:27-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327515",
               "story_id" => "42410825",
             "updated_at" => "2014-04-01T02:53:27-07:00"
    },
    "26327605" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:58:34-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327605",
               "story_id" => "42411125",
             "updated_at" => "2014-04-01T02:58:34-07:00"
    }
  },
        "count" => 91,
      "results" => [
    [ 0] {
       "id" => "26327605",
      "key" => "assignments"
    },
    [ 1] {
       "id" => "26327515",
      "key" => "assignments"
    },
    [ 2] {
       "id" => "26327355",
      "key" => "assignments"
    },
    [ 3] {
       "id" => "26003715",
      "key" => "assignments"
    },
    [ 4] {
       "id" => "26003725",
      "key" => "assignments"
    },
    [ 5] {
       "id" => "26003705",
      "key" => "assignments"
    },
    [ 6] {
       "id" => "26003695",
      "key" => "assignments"
    },
    [ 7] {
       "id" => "26003685",
      "key" => "assignments"
    },
    [ 8] {
       "id" => "26003675",
      "key" => "assignments"
    },
    [ 9] {
       "id" => "26003665",
      "key" => "assignments"
    },
    [10] {
       "id" => "26003655",
      "key" => "assignments"
    },
    [11] {
       "id" => "26003645",
      "key" => "assignments"
    },
    [12] {
       "id" => "26003635",
      "key" => "assignments"
    },
    [13] {
       "id" => "26003625",
      "key" => "assignments"
    },
    [14] {
       "id" => "26003615",
      "key" => "assignments"
    },
    [15] {
       "id" => "26003595",
      "key" => "assignments"
    },
    [16] {
       "id" => "26003585",
      "key" => "assignments"
    },
    [17] {
       "id" => "26003575",
      "key" => "assignments"
    },
    [18] {
       "id" => "26003545",
      "key" => "assignments"
    },
    [19] {
       "id" => "26003535",
      "key" => "assignments"
    }
  ],
        "users" => {
    "4576975" => {
         "account_id" => 2955165,
      "email_address" => "szinin@gmail.com",
          "full_name" => "Sergei Zinin",
           "headline" => nil,
                 "id" => "4576975",
         "photo_path" => "https://app.mavenlink.com/images/default_profile_photo/default.png"
    },
    "4578635" => {
         "account_id" => 2955165,
      "email_address" => "s.popov.design@gmail.com",
          "full_name" => "Slava Popov",
           "headline" => "Project Manager",
                 "id" => "4578635",
         "photo_path" => "https://mavenlink-file-assets-production.s3.amazonaws.com/attachments/final/2014-03-24/4578635/934c12_default"
    },
    "4601765" => {
         "account_id" => 2955165,
      "email_address" => "kutsko86@gmail.com",
          "full_name" => "Kutsko",
           "headline" => nil,
                 "id" => "4601765",
         "photo_path" => "https://app.mavenlink.com/images/default_profile_photo/default.png"
    }
  }
}
[
  [ 0] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:58:34-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327605",
             "story_id" => "42411125",
           "updated_at" => "2014-04-01T02:58:34-07:00"
  },
  [ 1] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:53:27-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327515",
             "story_id" => "42410825",
           "updated_at" => "2014-04-01T02:53:27-07:00"
  },
  [ 2] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:48:07-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327355",
             "story_id" => "42410425",
           "updated_at" => "2014-04-01T02:48:07-07:00"
  },
  [ 3] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:02:45-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003715",
             "story_id" => "41919685",
           "updated_at" => "2014-03-24T23:02:45-07:00"
  },
  [ 4] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:02:45-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003725",
             "story_id" => "41919685",
           "updated_at" => "2014-03-24T23:02:45-07:00"
  },
  [ 5] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:01:48-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003705",
             "story_id" => "41919195",
           "updated_at" => "2014-03-24T23:01:48-07:00"
  },
  [ 6] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:01:45-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003695",
             "story_id" => "41919195",
           "updated_at" => "2014-03-24T23:01:45-07:00"
  },
  [ 7] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:01:05-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003685",
             "story_id" => "41919185",
           "updated_at" => "2014-03-24T23:01:05-07:00"
  },
  [ 8] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:01:03-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003675",
             "story_id" => "41919185",
           "updated_at" => "2014-03-24T23:01:03-07:00"
  },
  [ 9] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:00:53-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003665",
             "story_id" => "41919165",
           "updated_at" => "2014-03-24T23:00:53-07:00"
  },
  [10] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:00:51-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003655",
             "story_id" => "41919165",
           "updated_at" => "2014-03-24T23:00:51-07:00"
  },
  [11] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T23:00:38-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003645",
             "story_id" => "41919105",
           "updated_at" => "2014-03-24T23:00:38-07:00"
  },
  [12] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T23:00:35-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003635",
             "story_id" => "41919105",
           "updated_at" => "2014-03-24T23:00:35-07:00"
  },
  [13] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T22:59:36-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003625",
             "story_id" => "41919115",
           "updated_at" => "2014-03-24T22:59:36-07:00"
  },
  [14] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:59:32-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003615",
             "story_id" => "41919115",
           "updated_at" => "2014-03-24T22:59:32-07:00"
  },
  [15] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:59:10-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003595",
             "story_id" => "41919005",
           "updated_at" => "2014-03-24T22:59:10-07:00"
  },
  [16] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T22:58:43-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003585",
             "story_id" => "41919035",
           "updated_at" => "2014-03-24T22:58:43-07:00"
  },
  [17] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:58:41-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003575",
             "story_id" => "41919035",
           "updated_at" => "2014-03-24T22:58:41-07:00"
  },
  [18] {
    "allocated_minutes" => 0,
          "assignee_id" => "4576975",
           "created_at" => "2014-03-24T22:57:36-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003545",
             "story_id" => "41919645",
           "updated_at" => "2014-03-24T22:57:36-07:00"
  },
  [19] {
    "allocated_minutes" => 0,
          "assignee_id" => "4578635",
           "created_at" => "2014-03-24T22:57:33-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26003535",
             "story_id" => "41919645",
           "updated_at" => "2014-03-24T22:57:33-07:00"
  }
]
2.0.0-p247 :003 > Mavenlink::Assignment.scoped.filter(assignee_id: 4601765).all
I, [2014-04-01T21:39:01.134834 #97129]  INFO -- : [Maven] Started GET /assignments with {"assignee_id"=>4601765}
I, [2014-04-01T21:39:02.768945 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:39:02.770528 #97129]  INFO -- : {
  "assignments" => {
    "26327355" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:48:07-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327355",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T02:48:07-07:00"
    },
    "26327515" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:53:27-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327515",
               "story_id" => "42410825",
             "updated_at" => "2014-04-01T02:53:27-07:00"
    },
    "26327605" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:58:34-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327605",
               "story_id" => "42411125",
             "updated_at" => "2014-04-01T02:58:34-07:00"
    }
  },
        "count" => 3,
      "results" => [
    [0] {
       "id" => "26327605",
      "key" => "assignments"
    },
    [1] {
       "id" => "26327515",
      "key" => "assignments"
    },
    [2] {
       "id" => "26327355",
      "key" => "assignments"
    }
  ]
}
[
  [0] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:58:34-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327605",
             "story_id" => "42411125",
           "updated_at" => "2014-04-01T02:58:34-07:00"
  },
  [1] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:53:27-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327515",
             "story_id" => "42410825",
           "updated_at" => "2014-04-01T02:53:27-07:00"
  },
  [2] {
    "allocated_minutes" => 0,
          "assignee_id" => "4601765",
           "created_at" => "2014-04-01T02:48:07-07:00",
              "current" => true,
    "estimated_minutes" => nil,
                   "id" => "26327355",
             "story_id" => "42410425",
           "updated_at" => "2014-04-01T02:48:07-07:00"
  }
]
2.0.0-p247 :004 > Mavenlink::Assignment.find(26327355)
I, [2014-04-01T21:39:54.274393 #97129]  INFO -- : [Maven] Started GET /assignments with {"only"=>"26327355"}
I, [2014-04-01T21:39:56.062903 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:39:56.063591 #97129]  INFO -- : {
  "assignments" => {
    "26327355" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4601765",
             "created_at" => "2014-04-01T02:48:07-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26327355",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T02:48:07-07:00"
    }
  },
        "count" => 1,
      "results" => [
    [0] {
       "id" => "26327355",
      "key" => "assignments"
    }
  ]
}
{
  "allocated_minutes" => 0,
        "assignee_id" => "4601765",
         "created_at" => "2014-04-01T02:48:07-07:00",
            "current" => true,
  "estimated_minutes" => nil,
                 "id" => "26327355",
           "story_id" => "42410425",
         "updated_at" => "2014-04-01T02:48:07-07:00"
}
2.0.0-p247 :005 > Mavenlink::Assignment.create(story_id: 42410425, assignee_id: 4578635, current: true)
I, [2014-04-01T21:41:23.298906 #97129]  INFO -- : [Maven] Started POST /assignments with {"assignment"=>{"story_id"=>42410425, "assignee_id"=>4578635, "current"=>true}}
I, [2014-04-01T21:41:25.300143 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:41:25.300886 #97129]  INFO -- : {
  "assignments" => {
    "26332775" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-04-01T06:41:25-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26332775",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T06:41:25-07:00"
    }
  },
        "count" => 1,
      "results" => [
    [0] {
       "id" => "26332775",
      "key" => "assignments"
    }
  ]
}
{
  "allocated_minutes" => 0,
        "assignee_id" => "4578635",
         "created_at" => "2014-04-01T06:41:25-07:00",
            "current" => true,
  "estimated_minutes" => nil,
                 "id" => "26332775",
           "story_id" => "42410425",
         "updated_at" => "2014-04-01T06:41:25-07:00"
}
2.0.0-p247 :006 > assignment = Mavenlink::Assignment.find(26332775)
I, [2014-04-01T21:42:11.948540 #97129]  INFO -- : [Maven] Started GET /assignments with {"only"=>"26332775"}
assignmentI, [2014-04-01T21:42:13.767499 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:42:13.768203 #97129]  INFO -- : {
  "assignments" => {
    "26332775" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-04-01T06:41:25-07:00",
                "current" => true,
      "estimated_minutes" => nil,
                     "id" => "26332775",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T06:41:25-07:00"
    }
  },
        "count" => 1,
      "results" => [
    [0] {
       "id" => "26332775",
      "key" => "assignments"
    }
  ]
}
{
  "allocated_minutes" => 0,
        "assignee_id" => "4578635",
         "created_at" => "2014-04-01T06:41:25-07:00",
            "current" => true,
  "estimated_minutes" => nil,
                 "id" => "26332775",
           "story_id" => "42410425",
         "updated_at" => "2014-04-01T06:41:25-07:00"
}
2.0.0-p247 :007 > assignment.current
true
2.0.0-p247 :008 > assignment.current = false
false
2.0.0-p247 :009 > assignment.current
false
2.0.0-p247 :010 > assignment.save
I, [2014-04-01T21:42:45.462682 #97129]  INFO -- : [Maven] Started PUT /assignments/26332775 with {"assignment"=>{"current"=>false, "estimated_minutes"=>nil}}
I, [2014-04-01T21:42:47.389346 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:42:47.390174 #97129]  INFO -- : {
  "assignments" => {
    "26332775" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-04-01T06:41:25-07:00",
                "current" => false,
      "estimated_minutes" => nil,
                     "id" => "26332775",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T06:42:46-07:00"
    }
  },
        "count" => 1,
      "results" => [
    [0] {
       "id" => "26332775",
      "key" => "assignments"
    }
  ]
}
true
2.0.0-p247 :011 > assignment.current
false
2.0.0-p247 :012 > assignment.reload
I, [2014-04-01T21:42:59.797905 #97129]  INFO -- : [Maven] Started GET /assignments with {"only"=>"26332775"}
I, [2014-04-01T21:43:01.072448 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:43:01.073216 #97129]  INFO -- : {
  "assignments" => {
    "26332775" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-04-01T06:41:25-07:00",
                "current" => false,
      "estimated_minutes" => nil,
                     "id" => "26332775",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T06:42:46-07:00"
    }
  },
        "count" => 1,
      "results" => [
    [0] {
       "id" => "26332775",
      "key" => "assignments"
    }
  ]
}
{
  "allocated_minutes" => 0,
        "assignee_id" => "4578635",
         "created_at" => "2014-04-01T06:41:25-07:00",
            "current" => false,
  "estimated_minutes" => nil,
                 "id" => "26332775",
           "story_id" => "42410425",
         "updated_at" => "2014-04-01T06:42:46-07:00"
}
2.0.0-p247 :013 > assignment.current
false
2.0.0-p247 :014 > assignment = Mavenlink::Assignment.find(26332775)
I, [2014-04-01T21:43:15.386839 #97129]  INFO -- : [Maven] Started GET /assignments with {"only"=>"26332775"}
assigI, [2014-04-01T21:43:17.149342 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:43:17.150185 #97129]  INFO -- : {
  "assignments" => {
    "26332775" => {
      "allocated_minutes" => 0,
            "assignee_id" => "4578635",
             "created_at" => "2014-04-01T06:41:25-07:00",
                "current" => false,
      "estimated_minutes" => nil,
                     "id" => "26332775",
               "story_id" => "42410425",
             "updated_at" => "2014-04-01T06:42:46-07:00"
    }
  },
        "count" => 1,
      "results" => [
    [0] {
       "id" => "26332775",
      "key" => "assignments"
    }
  ]
}
{
  "allocated_minutes" => 0,
        "assignee_id" => "4578635",
         "created_at" => "2014-04-01T06:41:25-07:00",
            "current" => false,
  "estimated_minutes" => nil,
                 "id" => "26332775",
           "story_id" => "42410425",
         "updated_at" => "2014-04-01T06:42:46-07:00"
}
2.0.0-p247 :015 > assignment.current
false
2.0.0-p247 :016 > assignment.destroy
I, [2014-04-01T21:43:35.234375 #97129]  INFO -- : [Maven] Started DELETE /assignments/26332775 with {}
I, [2014-04-01T21:43:36.912634 #97129]  INFO -- : [Maven] Received response:
I, [2014-04-01T21:43:36.913137 #97129]  INFO -- : {
  "errors" => [
    [0] {
      "message" => "Not found",
         "type" => "system"
    }
  ]
}
I, [2014-04-01T21:43:36.913188 #97129]  INFO -- : [Maven] REQUEST FAILED:
I, [2014-04-01T21:43:36.913514 #97129]  INFO -- : [
  [0] {
    "message" => "Not found",
       "type" => "system"
  }
]
Mavenlink::InvalidRequestError: {"errors"=>[{"type"=>"system", "message"=>"Not found"}]}
```