```ruby
Mavenlink::Invoice.scoped.all
I, [2014-04-01T22:31:06.923683 #99449]  INFO -- : [Maven] Started GET /invoices with {}
I, [2014-04-01T22:31:08.736276 #99449]  INFO -- : [Maven] Received response:
I, [2014-04-01T22:31:08.737179 #99449]  INFO -- : {
     "count" => 1,
  "invoices" => {
    "438375" => {
        "balance_in_cents" => 1000,
              "created_at" => "2014-03-21T23:39:24-07:00",
                "currency" => "USD",
      "currency_base_unit" => 100,
         "currency_symbol" => "$",
                   "draft" => false,
                "due_date" => "2014-04-20",
                      "id" => "438375",
            "invoice_date" => "2014-03-21",
                 "message" => "",
        "payment_schedule" => 30,
            "recipient_id" => nil,
                  "status" => "new",
                   "title" => "Invoice #00001",
              "updated_at" => "2014-03-21T23:39:24-07:00",
                 "user_id" => "4576975"
    }
  },
   "results" => [
    [0] {
       "id" => "438375",
      "key" => "invoices"
    }
  ]
}
[
  [0] {
      "balance_in_cents" => 1000,
            "created_at" => "2014-03-21T23:39:24-07:00",
              "currency" => "USD",
    "currency_base_unit" => 100,
       "currency_symbol" => "$",
                 "draft" => false,
              "due_date" => "2014-04-20",
                    "id" => "438375",
          "invoice_date" => "2014-03-21",
               "message" => "",
      "payment_schedule" => 30,
          "recipient_id" => nil,
                "status" => "new",
                 "title" => "Invoice #00001",
            "updated_at" => "2014-03-21T23:39:24-07:00",
               "user_id" => "4576975"
  }
]
```

```ruby
2.0.0-p247 :034 > Mavenlink::Invoice.find(438375)
I, [2014-04-01T22:32:07.242156 #99449]  INFO -- : [Maven] Started GET /invoices with {"only"=>"438375"}
I, [2014-04-01T22:32:08.958902 #99449]  INFO -- : [Maven] Received response:
I, [2014-04-01T22:32:08.960432 #99449]  INFO -- : {
     "count" => 1,
  "invoices" => {
    "438375" => {
        "balance_in_cents" => 1000,
              "created_at" => "2014-03-21T23:39:24-07:00",
                "currency" => "USD",
      "currency_base_unit" => 100,
         "currency_symbol" => "$",
                   "draft" => false,
                "due_date" => "2014-04-20",
                      "id" => "438375",
            "invoice_date" => "2014-03-21",
                 "message" => "",
        "payment_schedule" => 30,
            "recipient_id" => nil,
                  "status" => "new",
                   "title" => "Invoice #00001",
              "updated_at" => "2014-03-21T23:39:24-07:00",
                 "user_id" => "4576975"
    }
  },
   "results" => [
    [0] {
       "id" => "438375",
      "key" => "invoices"
    }
  ]
}
{
    "balance_in_cents" => 1000,
          "created_at" => "2014-03-21T23:39:24-07:00",
            "currency" => "USD",
  "currency_base_unit" => 100,
     "currency_symbol" => "$",
               "draft" => false,
            "due_date" => "2014-04-20",
                  "id" => "438375",
        "invoice_date" => "2014-03-21",
             "message" => "",
    "payment_schedule" => 30,
        "recipient_id" => nil,
              "status" => "new",
               "title" => "Invoice #00001",
          "updated_at" => "2014-03-21T23:39:24-07:00",
             "user_id" => "4576975"
}
2.0.0-p247 :035 > invoice = _
{
    "balance_in_cents" => 1000,
          "created_at" => "2014-03-21T23:39:24-07:00",
            "currency" => "USD",
  "currency_base_unit" => 100,
     "currency_symbol" => "$",
               "draft" => false,
            "due_date" => "2014-04-20",
                  "id" => "438375",
        "invoice_date" => "2014-03-21",
             "message" => "",
    "payment_schedule" => 30,
        "recipient_id" => nil,
              "status" => "new",
               "title" => "Invoice #00001",
          "updated_at" => "2014-03-21T23:39:24-07:00",
             "user_id" => "4576975"
}
2.0.0-p247 :036 > invoice.destroy
Mavenlink::RecordLockedError: The model is locked and cannot be deleted
```