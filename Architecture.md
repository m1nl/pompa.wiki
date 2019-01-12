### Diagram

[[images/pompa-architecture.svg|pompa-architecture]]

### Short summary

1. Ember.js admin frontend communicates with admin interface endpoint using JSON REST API
2. Rails engine is used both to provide two endpoints - admin interface and public

    > Admin / public endpoints are exposed via different URL namespaces (`/api/` and `/public/` by default). They can be also separated into two different application instances - for details please check comments in [pompa.yml.sample](https://github.com/m1nl/pompa-api/blob/master/config/pompa.yml.sample).

    - admin interface endpoint exposes all API calls required to set up and run a phishing campaign
    - public endpoint serves all resources (i.e. HTML pages, JavaScript files and images) for a phishing page
    - public endpoint receives all callbacks / reports when a phishing victim fulfills a specific goal

3. All non-binary data is stored in PostgreSQL database - ORM mapping is done using ActiveRecord framework
4. Rails engine is not used for any long-lived tasks. Phishing campaigns are processed as a number of different Sidekiq jobs (separate job for campaign processing, personalized email generation and their delivery). Jobs use Redis message queue to communicate with each other.
5. Redis is also used to perform any possible caching - as phishing pages and emails can be personalized for each victim using [Liquid](https://shopify.github.io/liquid/) templates, intermediate results are stored in Redis to speed-up generation of rendered views.