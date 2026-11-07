.PHONY: test test-unit test-browser test-installed
export PYTHONDONTWRITEBYTECODE := 1

test: test-unit test-browser

test-unit:
	@uvx pytest -q -p no:cacheprovider scripts/test_report.py

test-browser:
	@uvx --with playwright pytest -q -p no:cacheprovider scripts/test_browser.py

# For a pre-provisioned isolated runner; no dependency resolution or install.
test-installed:
	@python3 -m pytest -q -p no:cacheprovider scripts/test_report.py scripts/test_browser.py
