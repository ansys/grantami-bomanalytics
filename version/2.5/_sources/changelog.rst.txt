.. _ref_release_notes:

Release notes
#############

This document contains the release notes for the project.

See `CHANGELOG.md <https://github.com/ansys/grantami-bomanalytics/blob/main/CHANGELOG.md>`_ for release notes for v2.2.0 and earlier.

.. vale off

.. towncrier release notes start

`2.5.0 <https://github.com/ansys/grantami-bomanalytics/releases/tag/v2.5.0>`_ - December 03, 2026
=================================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Enable retries for all server requests
          - `#1188 <https://github.com/ansys/grantami-bomanalytics/pull/1188>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Convert class-scoped fixtures to class methods
          - `#1062 <https://github.com/ansys/grantami-bomanalytics/pull/1062>`_

        * - Use legacy autodoc interface with Sphinx 9
          - `#1128 <https://github.com/ansys/grantami-bomanalytics/pull/1128>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Chore: update CHANGELOG for v2.4.0
          - `#1001 <https://github.com/ansys/grantami-bomanalytics/pull/1001>`_

        * - Chore: update CHANGELOG for v2.4.1
          - `#1011 <https://github.com/ansys/grantami-bomanalytics/pull/1011>`_

        * - Fix broken test expectation for example 5-4 following pandas update
          - `#1121 <https://github.com/ansys/grantami-bomanalytics/pull/1121>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add 2026 R1 release VM to CI
          - `#967 <https://github.com/ansys/grantami-bomanalytics/pull/967>`_

        * - Update dependabot to use \`uv\` package ecosystem
          - `#978 <https://github.com/ansys/grantami-bomanalytics/pull/978>`_

        * - Update ansys actions
          - `#996 <https://github.com/ansys/grantami-bomanalytics/pull/996>`_

        * - Bump version number on main to 2.5.0.dev0
          - `#1002 <https://github.com/ansys/grantami-bomanalytics/pull/1002>`_

        * - Chore: Update missing or outdated files
          - `#1070 <https://github.com/ansys/grantami-bomanalytics/pull/1070>`_, `#1098 <https://github.com/ansys/grantami-bomanalytics/pull/1098>`_

        * - Update scripts and tests for 2027 R1
          - `#1093 <https://github.com/ansys/grantami-bomanalytics/pull/1093>`_

        * - Update ansys actions to 10.3.6
          - `#1096 <https://github.com/ansys/grantami-bomanalytics/pull/1096>`_

        * - Update dependabot groups
          - `#1109 <https://github.com/ansys/grantami-bomanalytics/pull/1109>`_

        * - Drop support for python 3.10 and 3.11
          - `#1116 <https://github.com/ansys/grantami-bomanalytics/pull/1116>`_

        * - Bump bomanalytics-openapi to 5.1.0rc0
          - `#1122 <https://github.com/ansys/grantami-bomanalytics/pull/1122>`_

        * - Update authors/maintainers to Synopsys, Inc. and ANSYS, Inc.
          - `#1129 <https://github.com/ansys/grantami-bomanalytics/pull/1129>`_

        * - Conditionally skip integration tests via actions variable
          - `#1137 <https://github.com/ansys/grantami-bomanalytics/pull/1137>`_

        * - Run post-build actions if integration checks are skipped
          - `#1141 <https://github.com/ansys/grantami-bomanalytics/pull/1141>`_

        * - Update test expectations and database creation scripts for 2027 R1
          - `#1143 <https://github.com/ansys/grantami-bomanalytics/pull/1143>`_

        * - Bump bomanalytics-openapi to stable release 5.1.0
          - `#1144 <https://github.com/ansys/grantami-bomanalytics/pull/1144>`_

        * - Prepare release 2.5.0rc0
          - `#1145 <https://github.com/ansys/grantami-bomanalytics/pull/1145>`_

        * - Allow Release job to run despite skipped server checks
          - `#1147 <https://github.com/ansys/grantami-bomanalytics/pull/1147>`_

        * - Manually update setup-uv, ansys, and PyPA actions
          - `#1160 <https://github.com/ansys/grantami-bomanalytics/pull/1160>`_

        * - Update examples skips and bump openapi-common to 2.4.2
          - `#1191 <https://github.com/ansys/grantami-bomanalytics/pull/1191>`_

        * - Add 2027 R1 server configuration and remove 2024 R1 server configuration
          - `#1194 <https://github.com/ansys/grantami-bomanalytics/pull/1194>`_

        * - Remove development server from CI on release branch
          - `#1197 <https://github.com/ansys/grantami-bomanalytics/pull/1197>`_

        * - Prepare 2.5.0 release
          - `#1198 <https://github.com/ansys/grantami-bomanalytics/pull/1198>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix mypy 2.3.0 type error in _bom_reader.py dict comprehension
          - `#1091 <https://github.com/ansys/grantami-bomanalytics/pull/1091>`_

        * - Upgrade certifi to patched 2026.10.19
          - `#1161 <https://github.com/ansys/grantami-bomanalytics/pull/1161>`_


`2.5.0rc0 <https://github.com/ansys/grantami-bomanalytics/releases/tag/v2.5.0rc0>`_ - October 07, 2026
======================================================================================================

.. tab-set::


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Convert class-scoped fixtures to class methods
          - `#1062 <https://github.com/ansys/grantami-bomanalytics/pull/1062>`_

        * - Use legacy autodoc interface with Sphinx 9
          - `#1128 <https://github.com/ansys/grantami-bomanalytics/pull/1128>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Chore: update CHANGELOG for v2.4.0
          - `#1001 <https://github.com/ansys/grantami-bomanalytics/pull/1001>`_

        * - Chore: update CHANGELOG for v2.4.1
          - `#1011 <https://github.com/ansys/grantami-bomanalytics/pull/1011>`_

        * - Fix broken test expectation for example 5-4 following pandas update
          - `#1121 <https://github.com/ansys/grantami-bomanalytics/pull/1121>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add 2026 R1 release VM to CI
          - `#967 <https://github.com/ansys/grantami-bomanalytics/pull/967>`_

        * - Update dependabot to use \`uv\` package ecosystem
          - `#978 <https://github.com/ansys/grantami-bomanalytics/pull/978>`_

        * - Update ansys actions
          - `#996 <https://github.com/ansys/grantami-bomanalytics/pull/996>`_

        * - Bump version number on main to 2.5.0.dev0
          - `#1002 <https://github.com/ansys/grantami-bomanalytics/pull/1002>`_

        * - Chore: Update missing or outdated files
          - `#1070 <https://github.com/ansys/grantami-bomanalytics/pull/1070>`_, `#1098 <https://github.com/ansys/grantami-bomanalytics/pull/1098>`_

        * - Update scripts and tests for 2027 R1
          - `#1093 <https://github.com/ansys/grantami-bomanalytics/pull/1093>`_

        * - Update ansys actions to 10.3.6
          - `#1096 <https://github.com/ansys/grantami-bomanalytics/pull/1096>`_

        * - Update dependabot groups
          - `#1109 <https://github.com/ansys/grantami-bomanalytics/pull/1109>`_

        * - Drop support for python 3.10 and 3.11
          - `#1116 <https://github.com/ansys/grantami-bomanalytics/pull/1116>`_

        * - Bump bomanalytics-openapi to 5.1.0rc0
          - `#1122 <https://github.com/ansys/grantami-bomanalytics/pull/1122>`_

        * - Update authors/maintainers to Synopsys, Inc. and ANSYS, Inc.
          - `#1129 <https://github.com/ansys/grantami-bomanalytics/pull/1129>`_

        * - Conditionally skip integration tests via actions variable
          - `#1137 <https://github.com/ansys/grantami-bomanalytics/pull/1137>`_

        * - Run post-build actions if integration checks are skipped
          - `#1141 <https://github.com/ansys/grantami-bomanalytics/pull/1141>`_

        * - Update test expectations and database creation scripts for 2027 R1
          - `#1143 <https://github.com/ansys/grantami-bomanalytics/pull/1143>`_

        * - Bump bomanalytics-openapi to stable release 5.1.0
          - `#1144 <https://github.com/ansys/grantami-bomanalytics/pull/1144>`_

        * - Prepare release 2.5.0rc0
          - `#1145 <https://github.com/ansys/grantami-bomanalytics/pull/1145>`_

        * - Allow Release job to run despite skipped server checks
          - `#1147 <https://github.com/ansys/grantami-bomanalytics/pull/1147>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix mypy 2.3.0 type error in _bom_reader.py dict comprehension
          - `#1091 <https://github.com/ansys/grantami-bomanalytics/pull/1091>`_


`2.4.1 <https://github.com/ansys/grantami-bomanalytics/releases/tag/v2.4.1>`_ - March 12, 2026
==============================================================================================

.. tab-set::


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare 2.4.1 release
          - `#1009 <https://github.com/ansys/grantami-bomanalytics/pull/1009>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update documentation to refer to 2026 R1 help
          - `#1007 <https://github.com/ansys/grantami-bomanalytics/pull/1007>`_


`2.4.0 <https://github.com/ansys/grantami-bomanalytics/releases/tag/v2.4.0>`_ - March 05, 2026
==============================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add a plot to test examples
          - `#816 <https://github.com/ansys/grantami-bomanalytics/pull/816>`_

        * - Use defusedxml for parsing boms
          - `#843 <https://github.com/ansys/grantami-bomanalytics/pull/843>`_

        * - Add support for Eco 25/05 XML format
          - `#869 <https://github.com/ansys/grantami-bomanalytics/pull/869>`_

        * - Add database_key and equivalent_references to record reference-based objects
          - `#874 <https://github.com/ansys/grantami-bomanalytics/pull/874>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update tornado to v6.5
          - `#796 <https://github.com/ansys/grantami-bomanalytics/pull/796>`_

        * - Upgrade plotly, add default renderer
          - `#865 <https://github.com/ansys/grantami-bomanalytics/pull/865>`_

        * - Upgrade ansys-grantami-bomanalytics-openapi to 5.0.0 release
          - `#949 <https://github.com/ansys/grantami-bomanalytics/pull/949>`_

        * - Bump ansys/actions from 10.1.5 to 10.2.3 and implement Zizmor fixes
          - `#963 <https://github.com/ansys/grantami-bomanalytics/pull/963>`_

        * - Bump ansys/actions to 10.2.4
          - `#971 <https://github.com/ansys/grantami-bomanalytics/pull/971>`_

        * - Bump nbconvert to v7.17.0
          - `#977 <https://github.com/ansys/grantami-bomanalytics/pull/977>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update lock file
          - `#836 <https://github.com/ansys/grantami-bomanalytics/pull/836>`_

        * - Add security.md file
          - `#837 <https://github.com/ansys/grantami-bomanalytics/pull/837>`_

        * - Update ``contributors.md`` with the latest contributors
          - `#854 <https://github.com/ansys/grantami-bomanalytics/pull/854>`_

        * - Fully qualify all XML references in bom_types modules
          - `#868 <https://github.com/ansys/grantami-bomanalytics/pull/868>`_

        * - Re-work allowed_types module to support multiple arguments
          - `#873 <https://github.com/ansys/grantami-bomanalytics/pull/873>`_

        * - Prepare 2.4.0rc0 release
          - `#950 <https://github.com/ansys/grantami-bomanalytics/pull/950>`_

        * - Replace dev VM with 2026 R1 release VM
          - `#966 <https://github.com/ansys/grantami-bomanalytics/pull/966>`_

        * - Revert 2.4.0rc0 changelog
          - `#968 <https://github.com/ansys/grantami-bomanalytics/pull/968>`_

        * - Prepare 2.4.0rc1 release
          - `#997 <https://github.com/ansys/grantami-bomanalytics/pull/997>`_

        * - Bump version number
          - `#1000 <https://github.com/ansys/grantami-bomanalytics/pull/1000>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update changelog for v2.3.0
          - `#849 <https://github.com/ansys/grantami-bomanalytics/pull/849>`_

        * - Update changelog for v2.3.1
          - `#860 <https://github.com/ansys/grantami-bomanalytics/pull/860>`_

        * - Add External Database example
          - `#953 <https://github.com/ansys/grantami-bomanalytics/pull/953>`_

        * - Fix changelog fragments
          - `#995 <https://github.com/ansys/grantami-bomanalytics/pull/995>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Bump version to 2.4.0.dev0
          - `#791 <https://github.com/ansys/grantami-bomanalytics/pull/791>`_

        * - Add 2025 R2 stable test VM
          - `#792 <https://github.com/ansys/grantami-bomanalytics/pull/792>`_

        * - Fix version number on main branch
          - `#810 <https://github.com/ansys/grantami-bomanalytics/pull/810>`_

        * - Enable vulnerability and code quality scanning
          - `#834 <https://github.com/ansys/grantami-bomanalytics/pull/834>`_

        * - Raise assertionerrors explicitly
          - `#844 <https://github.com/ansys/grantami-bomanalytics/pull/844>`_

        * - Update test database creation scripts
          - `#875 <https://github.com/ansys/grantami-bomanalytics/pull/875>`_

        * - Handle trailing slash on test server URL during test VM warmup
          - `#882 <https://github.com/ansys/grantami-bomanalytics/pull/882>`_

        * - Add missing dev dependencies to appropriate dependabot group
          - `#897 <https://github.com/ansys/grantami-bomanalytics/pull/897>`_

        * - Update tests and database preparation scripts for 2026 R1
          - `#913 <https://github.com/ansys/grantami-bomanalytics/pull/913>`_

        * - Update missing or outdated files
          - `#919 <https://github.com/ansys/grantami-bomanalytics/pull/919>`_, `#930 <https://github.com/ansys/grantami-bomanalytics/pull/930>`_

        * - Create security check workflow
          - `#929 <https://github.com/ansys/grantami-bomanalytics/pull/929>`_

        * - Fix failing integration tests after 2026 R1 update
          - `#935 <https://github.com/ansys/grantami-bomanalytics/pull/935>`_

        * - Add support for python 3.14
          - `#940 <https://github.com/ansys/grantami-bomanalytics/pull/940>`_

        * - Migrate to uv for package management and CI purposes
          - `#964 <https://github.com/ansys/grantami-bomanalytics/pull/964>`_

        * - Standardize uv run usage, add mypy to CI checks
          - `#972 <https://github.com/ansys/grantami-bomanalytics/pull/972>`_

        * - Fix permissions for documentation publish steps
          - `#976 <https://github.com/ansys/grantami-bomanalytics/pull/976>`_

        * - Stop cancelling all integration checks if one fails
          - `#982 <https://github.com/ansys/grantami-bomanalytics/pull/982>`_


  .. tab-item:: Test

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Fix custom Locations table name
          - `#884 <https://github.com/ansys/grantami-bomanalytics/pull/884>`_

        * - Convert warnings to errors during tests
          - `#891 <https://github.com/ansys/grantami-bomanalytics/pull/891>`_

        * - Add more specific assertions to examples tests
          - `#958 <https://github.com/ansys/grantami-bomanalytics/pull/958>`_


`2.3.1 <https://github.com/ansys/grantami-bomanalytics/releases/tag/v2.3.1>`_ - July 29, 2025
=============================================================================================

.. tab-set::


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update changelog with link to stable docs
          - `#850 <https://github.com/ansys/grantami-bomanalytics/pull/850>`_

        * - Refer to the documentation on ansys help that relates to the 2025 r2 release
          - `#855 <https://github.com/ansys/grantami-bomanalytics/pull/855>`_

        * - Prepare 2.3.1 release
          - `#859 <https://github.com/ansys/grantami-bomanalytics/pull/859>`_


`2.3.0 <https://github.com/ansys/grantami-bomanalytics/releases/tag/v2.3.0>`_ - July 10, 2025
=============================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Support 24/12 Eco BoM
          - `#693 <https://github.com/ansys/grantami-bomanalytics/pull/693>`_

        * - Optionally raise exceptions if a BoM can't be fully deserialized
          - `#702 <https://github.com/ansys/grantami-bomanalytics/pull/702>`_

        * - Test on multiple servers
          - `#710 <https://github.com/ansys/grantami-bomanalytics/pull/710>`_

        * - Feat/support v2 api
          - `#713 <https://github.com/ansys/grantami-bomanalytics/pull/713>`_

        * - Add part and process-level transport information to BoM Sustainability responses
          - `#719 <https://github.com/ansys/grantami-bomanalytics/pull/719>`_

        * - Add transport groupings by part and by category to sustainability summary results
          - `#724 <https://github.com/ansys/grantami-bomanalytics/pull/724>`_

        * - Improve documentation of Enum classes
          - `#726 <https://github.com/ansys/grantami-bomanalytics/pull/726>`_

        * - Re-organize test BoMs and payloads
          - `#727 <https://github.com/ansys/grantami-bomanalytics/pull/727>`_

        * - Add ImplactedSubstance and Compliance integration tests for 24/12 BoMs
          - `#735 <https://github.com/ansys/grantami-bomanalytics/pull/735>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Mark failing tests as xfail
          - `#718 <https://github.com/ansys/grantami-bomanalytics/pull/718>`_

        * - Add reprs for new result classes
          - `#730 <https://github.com/ansys/grantami-bomanalytics/pull/730>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Migrate to BoM Analytics Services V2
          - `#714 <https://github.com/ansys/grantami-bomanalytics/pull/714>`_

        * - Update jinja2 to 3.1.6
          - `#740 <https://github.com/ansys/grantami-bomanalytics/pull/740>`_

        * - Update ansys-openapi-common to 2.2.2
          - `#741 <https://github.com/ansys/grantami-bomanalytics/pull/741>`_

        * - Update bomanalytics-openapi to 4.0.0.dev165
          - `#751 <https://github.com/ansys/grantami-bomanalytics/pull/751>`_

        * - Update bomanalytics-openapi to v4.0.0rc1
          - `#781 <https://github.com/ansys/grantami-bomanalytics/pull/781>`_

        * - Update bomanalytics-openapi to 4.0.0rc4
          - `#786 <https://github.com/ansys/grantami-bomanalytics/pull/786>`_

        * - Update bomanalytics-openapi dependency to 4.0.0 stable release
          - `#787 <https://github.com/ansys/grantami-bomanalytics/pull/787>`_

        * - Remove private PyPI references
          - `#788 <https://github.com/ansys/grantami-bomanalytics/pull/788>`_

        * - Prepare 2.3.0rc0 release
          - `#820 <https://github.com/ansys/grantami-bomanalytics/pull/820>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare 2.3.0 release
          - `#848 <https://github.com/ansys/grantami-bomanalytics/pull/848>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Move bom types to submodule
          - `#703 <https://github.com/ansys/grantami-bomanalytics/pull/703>`_

        * - Pin plotly to <6 to avoid bug during documentation build
          - `#723 <https://github.com/ansys/grantami-bomanalytics/pull/723>`_

        * - Update examples to include transport results
          - `#728 <https://github.com/ansys/grantami-bomanalytics/pull/728>`_

        * - Documentation review
          - `#738 <https://github.com/ansys/grantami-bomanalytics/pull/738>`_

        * - Improve documentation for Granta MI reports bundle version support
          - `#779 <https://github.com/ansys/grantami-bomanalytics/pull/779>`_

        * - Add references to 24/12 BoM format in API documentation
          - `#780 <https://github.com/ansys/grantami-bomanalytics/pull/780>`_

        * - Include changelog in documentation
          - `#795 <https://github.com/ansys/grantami-bomanalytics/pull/795>`_

        * - Add an example of creating a BoM from Python classes directly
          - `#800 <https://github.com/ansys/grantami-bomanalytics/pull/800>`_, `#818 <https://github.com/ansys/grantami-bomanalytics/pull/818>`_

        * - Sankey diagram example
          - `#803 <https://github.com/ansys/grantami-bomanalytics/pull/803>`_

        * - Address example notebook formatting issues
          - `#805 <https://github.com/ansys/grantami-bomanalytics/pull/805>`_

        * - Re-organize examples to improve grouping and readability
          - `#817 <https://github.com/ansys/grantami-bomanalytics/pull/817>`_

        * - Add an example of creating a bom from a csv file
          - `#819 <https://github.com/ansys/grantami-bomanalytics/pull/819>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - chore: update CHANGELOG for v2.2.0
          - `#673 <https://github.com/ansys/grantami-bomanalytics/pull/673>`_

        * - Update License Date in Headers
          - `#681 <https://github.com/ansys/grantami-bomanalytics/pull/681>`_

        * - Add a call to BoM Analytics Services during VM start
          - `#706 <https://github.com/ansys/grantami-bomanalytics/pull/706>`_

        * - Warm up databases
          - `#708 <https://github.com/ansys/grantami-bomanalytics/pull/708>`_

        * - Run server_check.yml workflow for dependabot PRs
          - `#717 <https://github.com/ansys/grantami-bomanalytics/pull/717>`_

        * - Fix Dependabot Configuration for Private PyPI
          - `#742 <https://github.com/ansys/grantami-bomanalytics/pull/742>`_

        * - Allow dependabot server checks to run in parallel
          - `#748 <https://github.com/ansys/grantami-bomanalytics/pull/748>`_

        * - Move Integration Test check to top-level workflow
          - `#749 <https://github.com/ansys/grantami-bomanalytics/pull/749>`_

        * - docs: Update ``CONTRIBUTORS.md`` with the latest contributors
          - `#754 <https://github.com/ansys/grantami-bomanalytics/pull/754>`_

        * - Update database preparation scripts
          - `#771 <https://github.com/ansys/grantami-bomanalytics/pull/771>`_

        * - Use PyPI-authored publish action
          - `#772 <https://github.com/ansys/grantami-bomanalytics/pull/772>`_

        * - Generate provenance attestations
          - `#773 <https://github.com/ansys/grantami-bomanalytics/pull/773>`_

        * - Bump version to 2.3
          - `#776 <https://github.com/ansys/grantami-bomanalytics/pull/776>`_

        * - Use git SHA to pin action version
          - `#785 <https://github.com/ansys/grantami-bomanalytics/pull/785>`_

        * - Move release branch to use release VM
          - `#790 <https://github.com/ansys/grantami-bomanalytics/pull/790>`_


.. vale on