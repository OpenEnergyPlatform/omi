
Changelog
=========

current
--------------------
* Allow callers of the datapackage YAML generator to specify the shared project context; leave it empty by default instead of writing example project details (#141).

1.3.0 (2026-10-20)
--------------------
* Add eGon-data driven metadata helpers to the creation module: ``add-source`` (external stub or internal cross-reference), a documented-vs-missing coverage report, and merge-update wrappers that refresh a resource from a database table without overwriting curated fields; exposed as ``omi add-source`` and ``omi coverage`` [(#152)](https://github.com/OpenEnergyPlatform/omi/pull/152)
* Fix v1.5 conversion: a comma-separated string ``primaryKey`` is now split into a list instead of being iterated character by character, and an empty template ``foreignKeys`` stub is dropped [(#152)](https://github.com/OpenEnergyPlatform/omi/pull/152)
* Fix CSV inspection: detect the delimiter and fill resource stub defaults
* Fix the conversion contributor added by v1.6 -> v2 conversion: use the v2 ``roles`` key instead of ``role``, stamp the actual conversion date instead of a fixed 2021 date, and fix the missing spaces in its comment [(#156)](https://github.com/OpenEnergyPlatform/omi/pull/156)
* Fix database inspection: field types are the database's own type names (e.g. ``bigint``, ``text``, ``geometry(Point,4326)`` via ``format_type`` on PostgreSQL) instead of frictionless types that turned geometries into ``string`` and overwrote curated types on merge-update; fields carry ``nullable``; an empty schema name means the default schema [(#147)](https://github.com/OpenEnergyPlatform/omi/issues/147) [(#156)](https://github.com/OpenEnergyPlatform/omi/pull/156)
* Relax the requirements on pandas (``>=2.0,<3``), click (``>=8.0,<9``) and frictionless (``>=5.0,<6``) so OMI installs next to projects pinned to pandas 2.0, click 8.0 and pydantic 1 (e.g. eGon-data with Airflow 2); the test suite passes on pandas 2.0.3, click 8.0.4, frictionless 5.14.5 and pydantic 1.10 [(#156)](https://github.com/OpenEnergyPlatform/omi/pull/156)

1.2.0 (2026-04-30)
--------------------
* Add the creation module and create entry: They implement yaml based metadata creation, provide template feature to keep metadata creation DRY, provide functionality to setup the metadata structure & generate metadata from existing sources like datapackages and csv files, provide functionality to create the full datapackage.json and save it to file [(#127)](https://github.com/rl-institut/super-repo/pull/127)
* Enhance new creation module. The creator now offers a builder to integrate metadata creation into 3rd party code and add metadata during runtime, the new cleaner module helps to create proper and valid metadata.  [(#134)](https://github.com/rl-institut/super-repo/pull/134)
* Add api module to integrate omi with the OEP better. If users use omi locally they can now push/pull metadata to and form table resources which exists on the OEP [(#134)](https://github.com/rl-institut/super-repo/pull/134)
* Fixed a bug that prevented users from use omi as cli too [(#134)](https://github.com/rl-institut/super-repo/pull/134)
* Updated OEP-API usage path when retrieving metadata form a table available on the OEP as the URL pattern has changed on OEP side [(#134)](https://github.com/rl-institut/super-repo/pull/134)
* Fix template merge of template elements into complex structures like lists of empty dicts #142
* Extend the inspection module to support inspection of database tables and generate metadata skeletons based on the table structure. This includes mapping SQLAlchemy types to OEMetadata types and handling geometry types safely without requiring GeoAlchemy2. [(#147)](https://github.com/rl-institut/super-repo/pull/147)
* Add a new command to the OMI CLI to initialize a resource metadata YAML file based on an existing database table, utilizing the new inspection functionality.
* Add a new feature to check differences in the table schema documented in the metadata and actual table stored in the database. Checking CSV files is already available in frictionless.


1.1.0 (2025-03-25)
--------------------
* Finalize oemetadata v2.0 conversion functionality, it converts 100& of the properties form oemetadata v1.6.0 to v2.0.4 & allows for conversion of any similar oemetadata document to v20 [(#122)](https://github.com/rl-institut/super-repo/pull/122)

1.0.0 (2024-10-31)
--------------------
* Fully rewrite OMI and implement the json schema spec only, remove python class based parsing (#104)[https://github.com/OpenEnergyPlatform/omi/pull/104]
* Add a new conversion functionality to convert form v160 to v200 oemetadata [(#111)](https://github.com/rl-institut/super-repo/pull/111)

0.2.1 (2024-01-26)
--------------------
* Reorder metadata fields after the json input was compiled & prevent removing context fields if they are Null (#96)[https://github.com/OpenEnergyPlatform/omi/pull/96]

0.2.0 (2024-01-25)
--------------------
* Introduce OMIT_NONE_FIELDS in JSONCompiler class to ease removing / keeping none values in the metadata. By default None values are kept. (#72)[https://github.com/OpenEnergyPlatform/omi/pull/72]

0.1.2 (2023-01-27)
--------------------
* Fix datetime parser (PR#87)

0.1.1 (2022-11-29)
--------------------
* update parser for v15 to handle former v13 key names, also update outdated License (data-)class in oem_v15 structure. (PR#77)
* change the validation to return a report and enable report file creation option to the arguments of validation method. (PR#81)

0.1.0 (2022-11-18)
--------------------
* Add validation and helper functionality - validation based on json schema and the oemetadata schema files that are published for each release (PR#63)

0.0.9 (2022-10-31)
--------------------

* Fix bug that is raised if the input oemetadata does not contain the key _comment (PR#74)

0.0.8 (2022-10-20)
--------------------

* Add conversion to translate oemetadata from v1.4 to v1.5
* Add conversion option to OMIs CLI application
* Add conversion additional script that converts oemetadata from v1.4 to v1.5 without using OMI. thanks to @chrwm

* Fix oeo related isAbout and valueReference field names (PR#65)
* Introduce github actions: Add automation worfklows for pypi publish for test and official (PR#67)
* Introduce new directory and provide some use cases and example implementation for omi usage and improve general code quality (PR#61)
* Reintroduce automated testing (CI) that icludes omi unit test (parser, compiler) and more (PR#69)

0.0.7 (2022-06-02)
------------------

* Add oem_structure module: Introcude support for multipe OEMetadata structure representations
* add new Dialect for OEM v15
* Full support (except for validation) for OEP-Metadata v1.5


0.0.6 (2020-07-08)
------------------

* Fix compilation of null values
* Fix parsing of lists


0.0.5 (2020-05-12)
------------------

* Fixed compiler for None in date fields


0.0.4 (2019-12-06)
------------------

* Improved documentation
* Full support of OEP-Metadata 1.4
* Support for optional fields in metadata strings
