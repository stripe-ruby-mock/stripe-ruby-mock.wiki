If you find a missing Stripe behavior in StripeMock, feel free to create an issue and/or pull request for it.

### Modifying an Existing Resource Behavior

The resource request handlers are all in `lib/stripe_mock/request_handlers/`. Most likely you will need to modify one of these files.

`lib/stripe_mock/instance.rb` represents an instance of a stripe server. It's where most of the token logic lives, and where you should put helper methods used across resources.

### Adding a New Resource

The Customer resource is the most complete example. Start by studying these files and then creating new files with `customer` replaced by `card` in the file names:

- `spec/shared_stripe_examples/customer_examples.rb`: General specs for a resource. You probably won't need all of them
- `spec/support/stripe_examples.rb`: Add your new spec file and behavior to these two methods
- `stripe_mock/request_handlers/customers.rb`: The module that gets included in a StripeMock instance
- `stripe_mock/instance.rb`: The engine that mocks stripe. Include your new module here
- `stripe_mock.rb`: require your new request_handler here.

### Miscellaneous

When developing make sure to add `StripeMock.toggle_debug(true)` when you need it. It'll give you helpful info on what's going on between the Stripe gem and the StripeMock instance.

Thank you for your interest in contributing!