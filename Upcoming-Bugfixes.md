### Org-mode indent sometimes doesn't apply.
- **Culprit**: I've set it twice. Once as hook and before in the `eval-after-load` section.

### Org-mode indents don't align right
- **Solution:** Exclude module `adaptive-wrap`.
- **Caveats:** Long headlines can look wonky.