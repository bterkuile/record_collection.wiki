This is an example used in a project
====================================
It gives selection information for a paginated resource

Note that the html table is created using:
```haml
.multi-select-statistics
%table.with-selection{data: {resource: Project::Prince2.name.underscore, record_count: @projects.total_count}}

```
## Initializer code

```coffee
selector = $(document).multi_select
  changed: ->
    selection_text = "selected #{@selected_count()} of #{@total_count()} records"
    if totalCount = @get('table').data('recordCount')
      selection_text = "#{selection_text} (#{totalCount} total)"
    $('.multi-select-statistics').html selection_text
return unless selector
# Find all buttons in the table footer and attach the action given their action data attribute
return unless table = selector.get('table')
selector.trigger 'changed'
# Initialize table footer buttons
table.find('tfoot button').click ->
  ids = selector.selected_ids()
  return alert("Nothing selected") unless ids.length
  fire_action = true
  fire_action = false if $(@).data('confirmation') and not confirm($(@).data('confirmation'))
  if fire_action
    resource_ary = table.data('resource').split('/') # eg: ["migration", "migrate_line_onnet_without_cpe"]
    switch $(@).data('action')
      when 'edit'
        url = Routes["collection_edit_migration_#{resource_ary[1].pluralize()}_path"](ids: ids, reveal: 'yes')
      when 'subprocess'
        url = Routes["collection_edit_#{$(@).data('subprocess')}_#{resource_ary[1].pluralize()}_path"](migration_ids: ids)
      else
        # Assume a post action on the selected migrations eg: uncategorize, mark_seamless, etc
        url_spec = "#{$(@).data('action')}_#{resource_ary[0]}_#{resource_ary[1].pluralize()}_path"
        return alert("The desired action '#{url_spec}' does not exist") unless Routes[url_spec]
        url = Routes[url_spec]()
        $.post url, {ids: ids, js_redirect: 'yes'}
        return
    $.get url, (result)->
      $('#subprocess-modal .content').html result
      $('#subprocess-modal').foundation('reveal', 'open')
      App.setup($('#subprocess-modal'))
      $('#subprocess-modal .subprocess-back-button').click (e)->
        e.preventDefault()
        $('#subprocess-modal').foundation('reveal', 'close')
        false

```