## jp-estat is installed

It needs a free e-Stat application ID in `ESTAT_APP_ID`, in the `.env` of the profile that runs Hermes (`~/.hermes/.env` for the default profile, `~/.hermes/profiles/<name>/.env` for a named profile).
Register at https://www.e-stat.go.jp/mypage/user/preregister, then My Page → API機能（アプリケーションID発行）; for the URL field, `http://test.localhost/` is accepted for non-public use.

Then try: "What was Tokyo's population in the 2020 census, and Japan's?" or "How has the consumer price index moved over the last 12 months?"

Bugs and feature requests: https://github.com/TakeshiTGAL/hermes-plugin-estat/issues

Need a plugin built or an API connected to Hermes? Requests: https://www.upwork.com/freelancers/~01b2c9dfe2574dc4b4
