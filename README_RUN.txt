JOBRIGHT - FINAL INTEGRATED (FOLDER VERSION)

Project folders:
- code/
  - setup_and_run.py
  - pipelinescrapper_mod.py
  - pipelinescrapper_mod_with_branch_canonical.py
  - gui_runner_with_branch_canonical_INTEGRATED.py
  - dashboard_app_with_branch_canonical_INTEGRATED.py
- input/
  - canonical_majors_custom_full.xlsx
- output/
  - jobright_jobs.xlsx
  - branch_salary_dashboard_ready.xlsx
  - dom_snapshots/ (auto-created/updated)

How to run:
1) From the project root, set up environment and install dependencies:
   python code/setup_and_run.py

2) Start GUI:
   python code/setup_and_run.py gui

3) Or run dashboard directly:
   python code/setup_and_run.py dash

Behavior:
- Input canonical file is read from input/canonical_majors_custom_full.xlsx
- Scraped jobs Excel is saved automatically to output/jobright_jobs.xlsx
- Summary Excel is saved automatically to output/branch_salary_dashboard_ready.xlsx
- DOM snapshots and state files are saved automatically under output/dom_snapshots/
