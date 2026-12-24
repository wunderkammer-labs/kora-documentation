---
title: Field Value Presets
---
# Field Value Presets

Field Value Presets are predefined field options that can be used repeatedly across all projects and forms. For example, "Language" and "Country" fields will consistently have the same options available across multiple projects. Using a Field Value Preset for languages allows you to easily incorporate the same controlled vocabulary every time you use this category in a form.

## Navigating to the Field Value Presets Page
Navigating to Field Value Presets can take place from either the [dashboard](../projects/accessing_and_managing_projects_from_the_dashboard.md) or from a project's homepage.

* From the dashboard, you are able to navigate to the field value presets page from a project block using the **Quick Action** icon. <p align="center"> <img src="../forms-img/field_value_presets_1_annotated.png" width="100%" style="align:center" alt="Dashboard, with the Field Value Presets icon at the bottom of a project block boxed."> </p>

* Alternatively, you may select **Field Value Presets** from the project homepage using the Kora menu. <p align="center"> <img src="../forms-img/field_value_presets_2_annotated.png" width="100%" style="align:center" alt="Project page with both menus open and Field Value Presets boxed in each."> </p>

Either of these options will bring you to the field value presets page where you can create or edit the predefined options for fields across all projects and forms <p align="center"> <img src="../forms-img/field_value_presets_3_annotated.png" width="100%" style="align:center" alt="Field Value Presets page, with a list of presets below the Create a New Preset button."> </p>

## Field Value Preset Types

There are three levels of availability for field value presets: project, shared and stock. Selecting the appropriate tab on the *field value presets* tab will organize the presets into their type of availability. <p align="center"> <img src="../forms-img/field_value_presets_4_annotated.png" width="100%" style="align:center" alt="Field Value Presets page, with the All, Project, Shared and Stock tabs boxed."> </p>

The availability of field value presets is characterized in the following ways:

* Project presets will be available for the project for which the field value preset was created.

* Shared presets will be available across multiple projects.

* Stock presets are field value presets provided by us, that can be used and edited by administrators in any kora installation. The following stock presets are always originally available:

  * **URL_URI**: this [regex](https://en.wikipedia.org/wiki/Regular_expression) provides a pattern that helps with the entering of URLs.

  * **Boolean**: Provides True or False options for a field.

  * **Countries**: Provides a list of all possible countries for a field.

  * **Languages**: Provides a list of languages for a field

  * **US States**: Provides a list of all states located within the United States of America. <p align="center"> <img src="../forms-img/field_value_presets_5_annotated.png" width="100%" style="align:center" alt="The stock presets: URL_URI, Boolean, Countries, Languages and US States."> </p>

## Creating Field Value Presets
There are two types of field value presets you can create: a [regex](https://en.wikipedia.org/wiki/Regular_expression) preset or a list preset. Regex presets allow fields to check for a pattern that will accept certain types of field entries. List presets, on the other hand, allow predetermined list options to be used as field options. To create a field value preset, follow these steps:

1. Click the **Create a New Preset** on the *Field Value Presets* page. <p align="center"> <img src="../forms-img/field_value_presets_6_annotated.png" width="100%" style="align:center" alt="Field Value Presets page, with the Create a New Preset button boxed."> </p>

2. This will bring you to the page for creating field value presets. You may start by entering a name for your new preset. <p align="center"> <img src="../forms-img/field_value_presets_7_annotated.png" width="100%" style="align:center" alt="Create a New Field Value Preset page, with the box for the preset's name highlighted."> </p>

3. Next select the **Field Value Preset Type**. You may select either a regex or list preset. <p align="center"> <img src="../forms-img/field_value_presets_8_annotated.png" width="100%" style="align:center" alt="Field Value Preset Type list opened, with the Regex and List choices boxed."> </p>

4. If you are building a regex preset, then a text box will appear asking you to provide the necessary text pattern you are looking to search for. <p align="center"> <img src="../forms-img/field_value_presets_9_annotated.png" width="100%" style="align:center" alt="A Regex preset, with the box for the text pattern highlighted."> </p>

5. If you are building a list preset, then a box will appear asking you to enter the options that you want to be available for this preset option. <p align="center"> <img src="../forms-img/field_value_presets_10_annotated.png" width="100%" style="align:center" alt="A List preset with two options added and a third being typed in the boxed area."> </p>

6. Once you have created the desired characteristics for your field value presets, you have the option to make this preset available to all other projects within your kora installation. To do so, select the **Select to share with all projects** checkbox. <p align="center"> <img src="../forms-img/field_value_presets_11_annotated.png" width="100%" style="align:center" alt="The Share With All Projects option, with its checkbox boxed."> </p>

7. Click **Create Field Value Preset** to create your field Value Preset! <p align="center"> <img src="../forms-img/field_value_presets_12_annotated.png" width="100%" style="align:center" alt="Bottom of the page, with the Create Field Value Preset button boxed."> </p>
