# Changelog

## 0.1.5

- Show setup notes for ESTAT_APP_ID, two first prompts and where to report issues right after `hermes plugins install` (after-install.md).

## 0.1.4

With Tool Search left at its default, this plugin's tools are hidden, so the skill no longer sets requires_toolsets and stays in the model's skill list.


Hermes Tool Search lists only the first sentence of a tool description, cut at 60 characters. Those sentences now name Japan e-Stat statistics (population, households, wages, prices, prefectures) instead of starting with "Read-only." The read-only limit is the second sentence. The skill is `japan-statistics` (file `skills/estat-figures/SKILL.md`). Its index line names the same figures, and its first line tells the agent to `tool_search` for the e-Stat tools before `web_search`, then `tool_call`.

## 0.1.3

Tool descriptions are at most 1024 characters: `estat_search_tables` 470, `estat_table_info` 582, `estat_get_data` 447. Which survey to search, and how to name an area or a period, is in the estat-figures skill and the README. Each description still starts by saying the tool is read-only and what it returns. `estat_get_data` still says to report only numbers the call returned, not a remembered or approximate figure.

The same four free models were asked one qualification question on the previous descriptions (995 and 909, then 1258 and 1193) and on these. None of them answered. The chat reported `invalid_params` and did not send the message, including when every description was under 1024 characters. There is no before/after session count.

## 0.1.1

`ESTAT_APP_ID` was read from `os.environ` on each call, including when an unexpected error was scrubbed. One Hermes process can serve more than one profile, so that read can use another profile's application ID. Each call now reads it with `agent.secret_scope.get_secret`. With more than one profile, each profile needs its own `ESTAT_APP_ID`. An HTTP proxy set in the environment is not used for e-Stat requests, so a machine that can reach the network only through a proxy can no longer reach e-Stat. `requires_hermes` is now `>=0.21.4` (was `>=0.18`); this version is tested on 0.21.4 and later. Hermes 0.21.2 and 0.21.3 do not load this version. Hermes 0.18 through 0.21.1 do not check `requires_hermes`, so they still load it, but it is not tested there.

A limit of 0 is refused instead of being replaced with the default of 10. 10.0, fullwidth digits, and a short prefecture name are accepted. A sentence for a missing table does not include the table id.

Descriptions now name the Statistics Bureau of Japan, a monthly series, place names such as Tokyo, and the English name of the survey.
