```py
from azuma import Rule, RuleSet

rule = Rule.parse_raw(
    """
title: test
detection:
  foo:
    - bar
  condition: foo
logsource:
  category: test
"""
)

# Rule#match returns whether an event is matched with the rule or not
print(rule.match({"foo": "bar"}))  # True
print(rule.match({"foo": "-"}))  # False

# or you can create a rule from a file
rule = Rule.parse_file("./your_rule.yml")


# Use RuleSet if you want to do bulk matches
rule_set = RuleSet.from_dir("./rules/")
# RuleSet#match_all returns a list of rules matches with an event
rule_set.match_all({...})
```