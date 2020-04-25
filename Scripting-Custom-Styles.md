**This feature is under heave development and therefore the API for it is not stable and will be changed frequently.

This is a new feature that will be introduced in one of the upcoming versions of Threat Plates. As it still is in heavy development, there is no ETA on it. 

Also note that the Scripting API as is is not secure. With it, you can change all internal structures of Threat Plates, including your settings, and even destroy them. So, use with care. Especially, if you plan to import scripted custom styles from other users.

Current alpha version (v1): ...

The following Threat Plates functions are available.

You can also add functions to WoW events.

Functions must look like

    function(...)
      -- function code
    end

### Examples

#### Showing a hunter's mark icon above your current target's nameplate

**Function: Create**

    function(frame)
      frame:SetSize(36, 36)
      frame:SetPoint("CENTER", frame:GetParent(), "CENTER", 0, 50)
      
      frame.Icon = frame:CreateTexture(nil, "BACKGROUND")
      frame.Icon:SetAllPoints(frame)
    end

**Event: PLAYER_TARGET_CHANGED**

    function()
      if LastTarget then
        LastTarget.TPFrame.widgets.Script:Hide()
        LastTarget = nil
      end
      
      local GetNameplate = _G["C_NamePlate"]
      
      local plate = GetNameplate.GetNamePlateForUnit("target")
      if not plate then return end
      if not plate.TPFrame.widgets.Script.Icon then return end 
      
      plate.TPFrame.widgets.Script.Icon:SetTexture(132212)
      plate.TPFrame.widgets.Script:Show()
      
      LastTarget = plate
    end