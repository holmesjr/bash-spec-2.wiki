# Expect stub not to have been called

```bash

describe "when there are no triggers" "$(
  stub run_loader
  it 'does not run' "$(
    run_if_new_data
    expect $(stub_called_times run_loader) to_be '0'
  )"
)"

```