Taxonomies are used to create hierarchical categorizations or classifications. In the case of the ComponentBuilder, they are currently used to specify Component Slots and can also be used as the name of a parameter.

Default Taxonomies for Slots and for reserved Parameters are loaded with each project and cannot be edited directly nor deleted.

# Managing Taxonomies

![](taxonomies/taxonomies.jpg)

Taxonomies and its entries can be edited in the Taxonomies view. This can be opened in the General tab in the top bar with the Taxonomies button if it is not open already.

Taxonomies can have a name, description and also a key for easier lookup. The key does not need to be unique. 

Each taxonomy can have multiple taxonomy entries that can themselves have multiple child entries to create a hierarchical structure. 

Each entry also has a name, description and an unique key. The key only needs to be unique inside of the taxonomy and one is generated upon creation but can be customized. The key is also used for lookup as the names and descriptions will later be localized.

Entries can be moved around inside of its taxonomy via drag and drop. Also multiple can be selected and moved around. Entries cannot be moved to a different taxonomy.

## Import / Export

Taxonomies can be exported and imported via our [DXF](https://gitlab.tuwien.ac.at/simultangroup/SIMULTAN/-/wikis/FORMAT_dxf) format. Though the internal Ids do not get exported.

When importing, the ComponentBuilder tries to merge the imported taxonomies with existing ones. For this it checks if a taxonomy with the same name/key combo already exists. Then it compares the entries via their keys. If the entries differ, the existing taxonomy is replaces with the imported one.

The same also applies for the component export. If any exported component or parameter references a taxonomy entry, the whole taxonomy will be exported additionally.

# Parameter Names

![](taxonomies/parameter.jpg)

Parameter names can either have a normal text as its name or reference a taxonomy entry and use its name. To reference a taxonomy entry click on the Taxonomy Entry icon (`Aa`) button to the right of the name entry field in the property editor. Or you can also use the context menu in the component list on the property. 

When a parameter references a taxonomy entry, the taxonomy entry icon will appear in the component list and the button in the property editor will turn green.

![](taxonomies/parameter_tooltip.jpg)

Hovering overt the taxonomy entry icon in the component list will also show you the hierarchy inside the taxonomy of the entry.

Once a parameter references an entry and the name is changed manually, the reference will be lost and a text used instead. The reference can also be manually cleared in the context menu.

If the referenced taxonomy entry gets changed, the name of the parameter will also change to its new name. If the entry gets deleted, the parameter loses the reference to that entry but will keep the name.

# Component Slots

![](taxonomies/slot.jpg)

Component Slots were previously a predefined list which is now available as a default taxonomy. Also custom taxonomies can now be used as slots.

Changes to the taxonomy entries are also reflected in the slots. If the entry gets deleted, the slot will default back to the `Undefined Slot`.
