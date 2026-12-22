# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Nobody can reach Server0 | The `permit any` line is not in the list | `show access-lists` shows line 20 `permit any` |
| PC1 still reaches Server0 | List is not applied | `show ip interface gigabitethernet0/0` says `Inbound access list is 1` |
| PC1 still reaches Server0 | Wrong address in the deny line | `show access-lists` shows `deny host 192.168.1.20` |
| PC0 cannot reach Server0 | Addressing or gateway | PC0 is 192.168.1.10 with gateway 192.168.1.1; Server0 is 192.168.2.100 with gateway 192.168.2.1 |
| Counters stay at zero | No traffic has crossed the list | Send a ping from a PC, then run `show access-lists` again |
