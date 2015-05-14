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

# Expect stub to have been called with arguments

```bash
describe "when there are triggers" "$(
  stub run_loader

  create_triggers_database
  add_trigger 'bake-sale'
  add_trigger 'lemonade-stand'

  it 'runs the loader with the names of the datasets to load' "$(
    run_if_new_data
    expect $(stub_called_with_times run_loader bake-sale lemonade-stand) to_be '1'
  )"
)"
```
