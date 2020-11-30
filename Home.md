Public Class convirter
    Private Sub TextBox1_TextChanged(sender As Object, e As EventArgs) Handles TextBox1.TextChanged
        If TextBox1.Text = "" Then
            TextBox2.Text = ""
            TextBox3.Text = ""
            TextBox4.Text = ""
        End If
        If TextBox1.Text <> "" Then
            Dim x1 As Double = TextBox1.Text
            Dim x2 As Double = TextBox1.Text
            Dim x3 As Double = TextBox1.Text
            Dim v1, v2, v3 As Double
            Dim r1, r2, r3 As String
            Dim p3 As Char
            While (x1 > 0)
                v1 = x1 Mod 2
                x1 = x1 - v1
                x1 = x1 / 2
                r1 = v1.ToString + r1
            End While
            TextBox2.Text = r1

            While (x2 > 0)
                v2 = x2 Mod 8
                x2 = x2 - v2
                x2 = x2 / 8
                r2 = v2.ToString + r2
            End While
            TextBox3.Text = r2

            While (x3 > 0)
                v3 = x3 Mod 16
                If v3 >= 10 And v3 < 16 Then
                    If v3 = 10 Then
                        p3 = "A"
                    End If
                    If v3 = 11 Then
                        p3 = "B"

                    End If
                    If v3 = 12 Then
                        p3 = "C"

                    End If
                    If v3 = 13 Then
                        p3 = "D"

                    End If
                    If v3 = 14 Then
                        p3 = "E"

                    End If
                    If v3 = 15 Then
                        p3 = "F"

                    End If
                End If
                x3 = x3 - v3
                x3 = x3 / 16
                If v3 >= 10 And v3 < 16 Then
                    r3 = p3 + r3
                End If
                If v3 < 10 Or v3 = 16 Then
                    r3 = v3.ToString + r3
                End If
            End While
            TextBox4.Text = r3
        End If

    End Sub

End Class